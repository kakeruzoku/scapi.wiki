# Scapi Wikiへようこそ！

# インストール
コマンドプロンプト/シェルで以下のコマンドを実行:
```
pip install -U scapi
```

# 始める
例) ログインして自分のフォロワーを見る
```py
import scapi
import asyncio

async def main():
    session = await scapi.login("username","password") #ログイン
    me = await session.me()
    async for user in me.followers():
        print(user.username)

asyncio.run(main())
```

# site API
## 通信
> Scratchとの通信を簡単にするクラス
```py
class Response: #レスポンスを表すクラス
Response.status_code -> int #ステータスコード
Response.text -> str #本文
Response.headers -> CIMultiDict[str] #レスポンスヘッダー
Response.json() -> Any #jsonに変換

scapi.create_ClientSession(inp:Any=None) -> Requests # Requestsクラスを作成

class ClientSession(aiohttp.ClientSession): #通信を簡単にするクラス
ClientSession.header -> dict #[property] ヘッダー情報
ClientSession.cookie -> dict #[property] クッキー情報

await get(
  url:str, #送信したいURL
  *,
  data:Any=None, #メインデータ
  json:Any=None, #メインデータ(dataかjson片方指定可能)
  timeout:float=None, #タイムアウトまでの秒数
  params:dict=None, #タイムアウトまでの秒数
  header:dict=None, #ヘッダー(Noneで`header`の情報が参照されます。)
  cookie:dict=None, #クッキー(Noneで`cookie`の情報が参照されます。)
  check:bool=True #レスポンスをチェックするか。
) -> Response #リクエストを送信する
await post(...)
await put(...)
await delete(...)
"""
例外:
- `HTTPError` 全体のエラー これ以降で`HTTPError`が表記されていた場合や、データの取得・更新をする関数は以下のエラーも含まれます。
  - `ResponseError` レスポンスをチェックし、問題が起こった
    - `Unauthorized` 403か401
    - `TooManyRequests` 429
    - `HTTPNotFound` 404
    - `BadRequest` 400-499
    - `ServerError` 500-599
    - `BadResponse` レスポンスに `{"code":"BadRequest","message":""}` が含まれる
  - `HTTPFetchError` リクエスト中にエラーが起こった
  - `SessionClosed` セッションが閉じていた
"""

await close() #セッションを閉じる
```

## _BaseSiteAPI
> 多くのオブジェクトが継承しています。通常は`get_****`形式の関数から取得されるべきです。
```py
class _BaseSiteAPI(ABC): #基礎クラス
_BaseSiteAPI.raise_class -> Type #取得に失敗した時の例外クラス
_BaseSiteAPI.ClientSession -> ClientSession #紐づけられているClientSessionオブジェクト
_BaseSiteAPI.update_type -> str #更新する時のプロトコルタイプ(getなど)
_BaseSiteAPI.update_url -> str #更新先URL
_BaseSiteAPI.Session -> Session|None #紐ずけられているScratchのセッション
_BaseSiteAPI.session_closed -> bool #[property] セッションが閉じているか
await _BaseSiteAPI.update() #データをAPIから更新する
_BaseSiteAPI._update_from_dict(data:dict) #データを入力から更新する
_BaseSiteAPI.has_session -> bool #[property] セッションがあるか
_BaseSiteAPI.has_session_raise() #セッションを持っていない場合に例外を送出する
# 例外:`NoSession` セッションがない
await _BaseSiteAPI.session_close() #セッションを閉じる
await _BaseSiteAPI.link_session(
  session:Session, #Scratchのセッション
  if_close:bool=False #現在のClientSessionを閉じるか
) #Sessionを追加(or変更)する この影響でClientSessionも移ります。
```

## Session

```py
await scapi.login(username;str,password:str)  -> Session
"""
ログインする。通信セッションは必ず作成されます。
ライブラリはパスワードを保存しません。
例外:`LoginFailure` ログイン失敗
"""
await scapi.session_login(session_id:str) -> Session
"""
セッションIDからログインする
例外:`SessionNotFound` ログイン失敗
"""
class Session(_BaseSiteAPI): #Scratchのセッションを表す。
Session.status -> SessionStatus #アカウントの状態
Session.session_id -> str #セッションID
Session.ctoken -> str #Xtoken
Session.is_email_verified -> bool #メアドが認証済みか
Session.email -> str #メールアドレス
Session.scratcher -> bool #new scratcherか
Session.mute_status -> dict #ミュートのステータス
Session.username -> str #ユーザー名
Session.banned -> bool #banされているか(`True`になることのないように！)

await Session.logout() #ログアウトして、セッションも閉じます。
await Session.me() -> User #自分自身のユーザーオブジェクトを取得します。
create_Partial_myself -> User #部分的なユーザーオブジェクトを取得します。
async for Session.message(self, *, limit=40, offset=0) -> Activity #メッセージを取得します。
await Session.create_project(
  title:str|None=None, #タイトル。Noneで`Untitled`
  project_json:dict|None=None, #プロジェクトデータを入力
  remix_id:int|None=None #リミックスしたい場合はIDを指定する (Noneでリミックスしない)
) -> Project
"""
プロジェクトを作成する レート制限ないのでbanには気を付けよう！
例外: `HTTPError` 通信に失敗した。
"""

await Session.get_project(project_id:int) -> Project
await Session.get_user(username:str) -> User
await Session.get_studio(studio_id:int) -> Studio
"""
オブジェクトを取得して、セッションも連携する。
例外: `ObjectFetchError` 取得に失敗した。
"""


```
### SessionStatus
```

class SessionStatus: #アカウントの状態

#フラグ
SessionStatus.confirm_email_banner:bool 
SessionStatus.everything_is_totally_normal:bool 
SessionStatus.gallery_comments_enabled:bool 
SessionStatus.has_outstanding_email_confirmation:bool 
SessionStatus.must_complete_registration:bool 
SessionStatus.must_reset_password:bool 
SessionStatus.project_comments_enabled:bool 
SessionStatus.show_welcome:bool 
SessionStatus.unsupported_browser_banner:bool 
SessionStatus.userprofile_comments_enabled:bool 
SessionStatus.with_parent_email:bool #親のメアドを登録しているか

#権限
SessionStatus.admin:bool #Adminか Trueになることなんてないね
SessionStatus.educator:bool #教師垢てきな
SessionStatus.educator_invitee:bool 
SessionStatus.invited_scratcher:bool #Scratcherの招待が来てるか?
SessionStatus.mute_status:dict #コメントのミュートのステータス?
SessionStatus.new_scratcher:bool #new_scratcherか
SessionStatus.scratcher:bool #scratcherか
SessionStatus.social:bool 
SessionStatus.student:bool #生徒垢か

#ユーザー情報
SessionStatus.banned:bool #banned? Trueにならないように心がけてね
SessionStatus.birthMonth:int #生まれた月
SessionStatus.birthYear:int #生まれた年
SessionStatus.classroomId:int|None #生徒垢ならクラスID
SessionStatus.dateJoined:str #入った日時 datetime版は SessionStatus.joined_dt
SessionStatus.email:str #メアド
SessionStatus.gender:str #性別
SessionStatus.id:int #ユーザーID
SessionStatus.should_vpn:bool #VPNがいるか ST垢でTrueになるらしい
SessionStatus.thumbnailUrl:str #アイコンURL
SessionStatus.token:str #X token
SessionStatus.username:str #ユザネ

SessionStatus.joined_dt:datetime.datetime #入った日時
```
## Project
```py
scapi.get_project(project_id:int,*,ClientSession=None) -> Project #プロジェクトを取得する

scapi.create_Partial_Project(project_id:int,author_name:str|None=None,*,ClientSession:.ClientSession|None=None,session:Session|None=None) -> Project: #部分的なプロジェクトをを作成する

async for scapi.explore_projects(*, query:str="*", mode:str="trending", language:str="en", limit:int=40, offset:int=0,ClientSession:ClientSession=None) -> Project
#傾向から取得する

async for scapi.search_projects(query:str, *, mode:str="trending", language:str="en", limit:int=40, offset:int=0,ClientSession:common.ClientSession=None) -> Project
#検索から取得する

class Project(base._BaseSiteAPI): #プロジェクトを表す

"==,<,>,<=,>=" プロジェクトIDで比較
int(Project) #プロジェクトID

Project.id:int #ID
Project.project_token:str #プロジェクトtoken

Project.author:User #作者
Project.title:str #タイトル
Project.instructions:str #使い方
Project.notes:str #メモとクレジット

Project.loves:int #好き
Project.favorites:int #お気に入り
Project.remix_count:int #リミックス
Project.views:int #閲覧

Project._created:str #作成日時(str)
Project._shared:str #共有日時(str)
Project._modified:str #最終更新(str)
Project.created:datetime.datetime #作成日時
Project.shared:datetime.datetime #共有日時
Project.modified:datetime.datetime #最終更新

Project.comments_allowed:bool #コメントOK?
Project.remix_parent:int|None #リミックス親
Project.remix_root:int|None #リミックス元(根本)

Project.thumbnail_url:str #[property] サムネイルURL
Project.url:str #[property] URL

async for Project.remixes(self, *, limit=40, offset=0) -> Project #リミックスのプロジェクトを返します。

await Project.create_remix(self,title:str|None=None) -> Project
#リミックスを作成します。 
#例外 exception.NoSession() セッションがない

await download() -> dict #プロジェクトデータをダウンロードする
await studios(self, *, limit=40, offset=0)

#途中#
```
# その他のツール
```py
scapi.split(
  raw:str, #探したい対象
  text_before:str, #対象の前の文字
  text_after:str #対象の後の文字
) -> str|None #文字の中からデータを探します。なかったらNone
scapi.split_int(raw:str, text_before:str, text_after:str) -> int|None #scapi.split で自動的にintに変換します。なかったらNone
scapi.to_dt(
  text:str, #変換したいデータ
  default:Any=None #エラーが起こったときに返す値
) -> datetime.datetime|Any #テキストからdatetimeに変換します。
```
