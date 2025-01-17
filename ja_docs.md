# Scapi Wikiへようこそ！

非同期実行について知りたい場合は[こちら](https://github.com/kakeruzoku/scapi/wiki/what_is_async )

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

set_proxy(self,url:str|None=None,auth:aiohttp.BasicAuth|None=None)
#プロキシ設定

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
await scapi.login(username;str,password:str) -> Session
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

await logout() #ログアウトして、セッションも閉じます。

await me() -> User #自分自身のユーザーオブジェクトを取得します。
create_Partial_myself -> User #部分的なユーザーオブジェクトを取得します。
await my_classroom() -> Classroom|None #生徒垢なら、クラスを取得する

await create_project(
  title:str|None=None, #タイトル。Noneで`Untitled`
  project_json:dict|None=None, #プロジェクトデータを入力
  remix_id:int|None=None #リミックスしたい場合はIDを指定する (Noneでリミックスしない)
) -> Project

async for message(limit=40, offset=0) -> Activity #メッセージを取得します。
async for feed(limit=40, offset=0) -> Activity #他ユーザーの活動状況を見ます
async for backpack(limit=40, offset=0) -> Backpack #バックパック
async for viewed_projects(limit=40, offset=0) -> Project #プロジェクトの閲覧履歴を見ます

"""
プロジェクトを作成する レート制限ないのでbanには気を付けよう！
例外: `HTTPError` 通信に失敗した。
"""

await get_project(project_id:int) -> Project
await get_user(username:str) -> User
await get_studio(studio_id:int) -> Studio
"""
オブジェクトを取得して、セッションも連携する。
例外: `ObjectFetchError` 取得に失敗した。
"""


```
### SessionStatus
```py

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

async for remixes(self, *, limit=40, offset=0) -> Project #リミックスのプロジェクトを返します。

await create_remix(self,title:str|None=None) -> Project
#リミックスを作成します。 
#例外 exception.NoSession() セッションがない

await load_json() -> dict #プロジェクトデータをダウンロードする
await download(
  save_path, #保存先ファイルパス
  filename:str|None=None, #保存先ファイル名(拡張子は勝手に.sb3になります)Noneで[プロジェクトID]_[時間].sb3
  log:bool=False #ログを表示するか
) -> str #保存されたパス

await love(love:bool=True) -> bool #好きを設定します。返り値はステータスを変更したか
await favorite(favorite:bool=True) -> bool #↑のfavorite版
await view() -> bool #閲覧を送信する。返り値は成功したか

await edit(
  comment_allowed:bool|None=None, #コメントを許可するか
  title:str|None=None, #タイトル
  instructions:str|None=None, #使い方
  notes:str|None=None, #メモとクレジット
) #編集する
await set_thumbnail(thumbnail:bytes|str) #サムネイルを編集する 画像データならbytes ファイルパスならstrを入力
await set_json(data:dict|str) -> bool #中身を編集する 返り値は成功したか

async for studios(limit=40, offset=0) -> Studio #スタジオリストを取得する
await get_comment_by_id(id:int) -> Comment #IDからコメントを取得する
async for get_comments(limit=40, offset=0) -> Comment #コメントリストを取得する
await post_comment(content:str, *, parent_id="", commentee_id="") -> Comment: #コメントを投稿する
comment_event() -> CommentEvent #コメントイベントを作成する。

await share(share:bool) #共有非共有を変更する
await visibility() -> dict #プロジェクトのステータスを見る(作者のみ)
```

## Studio
```py
scapi.get_studio(studio_id:int,*,ClientSession=None) -> Studio #スタジオを取得する

scapi.create_Partial_studio(studio_id:int,*,ClientSession:ClientSession|None=None,session:Session|None=None) -> Studio: #部分的なスタジオをを作成する

async for scapi.explore_studios(*, query:str="*", mode:str="trending", language:str="en", limit:int=40, offset:int=0,ClientSession:ClientSession=None) -> Studio
#傾向から取得する

async for scapi.search_studios(query:str, *, mode:str="trending", language:str="en", limit:int=40, offset:int=0,ClientSession:common.ClientSession=None) -> Studio
#検索から取得する

class Studio(base._BaseSiteAPI): #スタジオを表す

Studio.id:int #ID
Studio.title:str #タイトル
Studio.description:str #説明
Studio.author_id:int #所有者のID

Studio.open_to_all:bool #誰でもプロジェクト入れれるかか
Studio.comments_allowed:bool #コメントできるか

Studio._created:str #作られた
Studio._modified:str #編集
Studio.created:datetime.datetime #作られた
Studio.modified:datetime.datetime #集

Studio.follower_count:int #フォロワー
Studio.manager_count:int #マネージャー
Studio.project_count:int #プロジェクト

Studio.image_url:str #[property] サムネイルURL
Studio.url:str #[property] url

await get_comment_by_id(id:int) -> Comment #IDからコメントを取得する
async for get_comments(limit=40, offset=0) -> Comment #コメントリストを取得する
await post_comment(content:str, *, parent_id="", commentee_id="") -> Comment: #コメントを投稿する
comment_event() -> CommentEvent #コメントイベントを作成する。

await follow(follow:bool) #フォローする

await set_thumbnail(
  thumbnail:bytes|str, #bytes->画像でーた str->画像パス
  filetype:str="png" #ファイルの拡張子
) #サムネイルをアップロードする
await edit(
  title:str|None=None, #タイトル
  description:str|None=None #説明
) #編集する
await open_adding_project(is_open:bool=True) #プロジェクト欄を開ける(閉める)
await open_comment(
  is_open:bool=True, #開けるか
  is_update:bool=False #確実に状況を反映するか(toggle-commentsだけなので、確実に変えたいか)
):

await invite(username:str) #招待する
await accept_invite() #招待を承認する
await promote(username:str) #マネージャーに上げる
await remove_user(username:str) #ユーザーを削除する
await transfer_ownership(username:str,password:str) #オーナー権限を渡す
await leave(username:str) #抜ける

await add_project(project_id:int) #プロジェクト入れる
await remove_project(project_id:int) #プロジェクト削除

async for projects(limit=40, offset=0) -> Project #プロジェクトリスト
async for curators(limit=40, offset=0) -> user #キュレーターリスト
async for managers(limit=40, offset=0) -> user #マネージャーリスト
await host() -> user #オーナー

async for activity(limit=40, offset=0) -> Activity #アクティビティ(履歴)を見る
await roles() -> dict #自分のロールを見る
```

## User
```py
scapi.get_user(username:str,*,ClientSession=None) -> Studio #ユーザーを取得する

def create_Partial_User(username:str,user_id:int|None=None,*,ClientSession:ClientSession|None=None,session:Session|None=None) -> User: #部分的なユーザーを取得する

class User(base._BaseSiteAPI): #ユーザーを表す

User.id:int # ID
User.username:str #ゆざね

User._join_date:str 
User.join_date:datetime.datetime #参加日時

User.about_me:str #私について
User.wiwo:str #取り組んでいること
User.country:str #国
User.scratchteam:bool #ST?

User._website_data:common.Response|None #websiteデータ

User.icon_url #[property] アイコンURL

await load_website(reload:bool=False) -> common.Response #ユーザーページを取得する
await exist(use_cache:bool=True) -> bool #ユーザーページがあるか
await is_new_scratcher(use_cache:bool=True) -> bool #New Scratcherか
await message_count() -> int #メッセージ数
message_event(interval=30) -> MessageEvent #メッセージイベントを作成する

await featured_data() -> dict #注目のプロジェクト欄を見る
# {"label":str,"title":str,"id":int,"object":Project}

await follower_count() -> int
async for followers(limit=40, offset=0) -> User
await is_followed(username:str) -> bool #フォローされているか
await following_count() -> int
async for following(limit=40, offset=0) -> User
await is_following(username:str) -> bool #フォローしているか

await project_count() -> int
async for projects(limit=40, offset=0) -> Project
await favorite_count() -> int
async for favorites(limit=40, offset=0) -> Project
await love_count() -> int
async for loves(start_page=1, end_page=1) -> Project
async for activity(limit=1000) -> activity.Activity

await get_comment_by_id(id:int) -> Comment #IDからコメントを取得する 時間かかる
async for get_comments(start_page=1, end_page=1) -> Comment #コメントリストを取得する
await post_comment(content:str, *, parent_id="", commentee_id="") -> Comment: #コメントを投稿する
comment_event() -> CommentEvent #コメントイベントを作成する。

await toggle_comment(self)#コメントのオンオフ切り替える
await edit(
  about_me:str|None=None, #私について
  wiwo:str|None=None, #私が取り組んでいること
  featured_project_id:int|None=None, #プロジェクトID
  featured_label:Literal["Featured","ProjectFeatured","Tutorial","Work In Progress","Remix This!","My Favorite Things","Why I Scratch"]|None=None, #注目のプロジェクトのラベル
) #編集する
await change_icon(icon:bytes|str,filetype:str="png") #アイコンを変える

await follow(follow:bool) #フォロー(/解除)する
```

## Comment
```py
scapi.create_Partial_Comment(comment_id:int,place:Project|Studio|User,author:User|None=None,content:str|None=None,*,ClientSession:common.ClientSession|None=None,session:Session|None=None) -> Comment|UserComment: #部分的なコメントを作成します。

class Comment(base._BaseSiteAPI): #コメントを表す

Comment.id:int #コメントID
Comment.place:Project|Studio|User
Comment.type:Literal["Project","Studio","User"]
Comment.parent_id:int|None #コメント親ID
Comment.commentee_id:int|None #メンションしたユーザーID
Comment.content:str #本文
Comment.send_dt:datetime.datetime #コメントした時間
Comment.author:User #コメントしたユーザー
Comment.reply_count:int #返信数
Comment._parent_cache:Comment #親コメントのキャッシュ

await get_parent_comment(use_cache:bool=True) -> Comment|None #親コメントを取得 キャッシュあり
async for get_replies(limit=40, offset=0) -> Comment #返信を取得
await reply(content, *, commentee_id=None) -> Comment #返信する
await delete() -> bool #コメントを消す
await report() -> bool #コメントを報告する

class UserComment(Comment): #「ユーザー」のコメント (STが2.0仕様のままにしたので)
#Commentと同じ関数を使用可能です。
UserComment.page:int #最後に取得した時のページ数 update() の高速化に使用。
UserComment._reply_cache:list[Comment] #返信のキャッシュ
```

## Forum
```py
class ForumCategoryType(Enum): #フォーラムのカテゴリ
#.name がフォーラム名で .valueがフォーラムID
#↑ & -> and / " " -> _ / ' -> ""

ForumCategoryType.value_of(target_value:int) -> ForumCategoryType #カテゴリIDから生成する

#作成中#
```

## Activity

```py
class Activity: #なんかのイベントを表す

Activity.id:int #ID
Activity.type:ActivityType #種類
Activity.actor:User|None #実行者
Activity.target:Comment|Studio|Project|User|None #結果としてできたもの/場所
Activity.place:Studio|Project|User|None #場所
Activity.datetime:datetime.datetime #実行された時間
```
**注意点**
- Userのアクティビティは時間が正確ではない(値は予想されるなかで一番遅い時間)
- StudioBecome***** は(Scratchの仕様上) actorがなった人、targetがさせた人になる(=逆)
- actor等のオブジェクトは完ぺきではない。エラーが出たら.update()しとくべき。
- ActivityType.unknown / warnings.warn / エラー が出たらissesで報告お願いします。

### ActivityType
valueは変更されることがあります！
```py
class ActivityType(Enum):
#[message/User/Studio/feed]
unknown=0

#Studio Activity
StudioBecomeCurator=1 #[x o o o]
StudioBecomeManager=2 #[o o o o]
StudioBecomeHost=3 #[o x o o]
StudioInviteCurator=4 #[o x x x]

StudioRemoveCurator=5 #[x x o x]
StudioRemoveProject=6 #[x x o x]

StudioAddProject=7 #[x o o x]

StudioUpdate=8 #[x x o x]
StudioActivity=9 #[o x x x]
StudioFollow=10 #[x o x x]

#project
ProjectLove=11 #[o o x x]
ProjectFavorite=12 #[o o x x]
ProjectShare=13 #[x o x o]
ProjectRemix=14 #[x x x o]

#User Activity
UserFollowing=15 #[o o x o]

#Forum
ForumPost=16 #[o x x x]

#Comment
Comment=17 #[o x x x]

```

## classroom

```py
Classroom = await get_classroom(classroom_id:int,*,ClientSession=None)
Classroom = await get_classroom_by_token(class_token:str,*,ClientSession=None)
Classroom = create_Partial_classroom(class_id:int,class_token:str|None=None,*,ClientSession:common.ClientSession|None=None,session:Session|None=None)

class Classroom(base._BaseSiteAPI): #クラスを表す

Classroom.id:int#ID
Classroom.classtoken:str|None #招待token
Classroom.title:str #タイトル
Classroom._created:str
Classroom.created:datetime.datetime #作成日時
Classroom.educator:User #先生

await studio_count() #クラススタジオ数
async for studios(start_page=1, end_page=1) -> Studio #クラススタジオ
await student_count() #生徒数
async for students(start_page=1, end_page=1) -> Studio #生徒
await create_student_account(
  username:str, #登録したいユーザー名
  password:str, #パスワード
  birth_day:datetime.date, #誕生日
  gender:str, #性別
  country:str #国
) -> Session #作成されたアカウント
#↑1IPで90垢程度で429らしいです


```

# Cloud
## _BaseCloud
```py
class _BaseCloud:

_BaseCloud.is_connect -> bool #[property] 接続しているか
_BaseCloud.websocket -> aiohttp.ClientWebSocketResponse|None #[property] Websocketを表す

await connect(
  timeout:int=10 #接続時のタイムアウト時間
) #接続する。(接続するまでブロッキング)

get_vars() -> dict #変数を取得する。

await set_var(
  variable:str, #変数名
  value:str|float|int #値
):

await set_vars(
  data:dict[str,str|float|int] #保存したいデータリスト
)

event(reconnection_count: int = 10) #クラウドイベントを生成

await close() #閉じる

# with 文が使用できます(自動開閉) 詳しくはそれぞれの例を参照

```

## TurboWarpCloud

```py
get_tw_cloud(
  project_id:int|str,
  clientsession:common.ClientSession|None=None,
  purpose:str="unknown", #ターボワープクラウドを使う理由
  contact:str="unknown", #連絡先
  server_url:str="wss://clouddata.turbowarp.org"
) -> TurboWarpCloud:

#例
import scapi
import asyncio
from pprint import pprint

async def do():
    async with scapi.get_tw_cloud(612229554) as tw:
        for i in range(100):
            pprint(tw.get_vars())
            await asyncio.sleep(0.1)
```

# イベント
## BaseEvent
```py
class _BaseEvent: #すべてのイベントに共通するやつ

_BaseEvent.interval:float #更新間隔

_call_event(event_name:str,*arg) #イベントを呼ぶ

@_BaseEvent.event #イベントを登録する
def event_name(): #引数の数とかはいろいろある 最後に *arg つけたり初期値を設定しとくとエラーになりにくい
    pass
# on_ready→準備できたらつく

run(
  is_task=True, #asyncio.runで中に入っているなら「True」でなければ「False」(project取得とかでだいたい中に入ってるはず)
)

#実行しているタスクのブロッキングを行いたい場合(is_task=True のみ)、awaitをつけるだけ(taskにawaitをしてる)
await run()

stop() #停止させる。ブロッキングからも抜け出す
```
## CommentEvent
```py
#コメントが来たら でイベントを作れる 返信は無理

import scapi
async def run():
    u = await scapi.get_user("-25kakeru-25")
    event = u.comment_event()

    @event.event
    def on_ready():
        print("running...")

    @event.event
    def on_comment(comment:Comment):
      print(f"{comment.author.username} がコメントしました。 {comment.content}")

    await event.run()
    await u.session_close()

asyncio.run(run())
```

## MessageEvent
```py
#メッセージ数が変わったら でイベントを作れる

import scapi
async def run():
    u = await scapi.get_user("-25kakeru-25")
    event = u.message_event()

    @event.event
    def on_ready():
        print("running...")

    @event.event
    def on_change(old,new):
      print(f"{u.username} のメッセージ数が {old} から {new} になりました。")

    await event.run()
    await u.session_close()

asyncio.run(run())
```

```py
#メッセージ でイベントを作れる

import scapi
async def run():
    s = await scapi.login("username","password")
    event = s.message_event()

    @event.event
    def on_ready():
        print("running...")

    @event.event
    def on_activity(activity):
      print(activity)

    await event.run()
    await s.session_close()

asyncio.run(run())
```

## CloudEvent
```py
#クラウド変数のイベント

import scapi
async def do():
    async with scapi.get_tw_cloud(612229554) as tw:
        event = tw.event()

        @event.event
        def on_ready():
            print("running...")

        @event.event
        def on_set(variable,value):
            print("set",variable,value)

        await event.run()
asyncio.run(run())
```


# その他のツール
## API
```py
await send_password_reset_email( #パスワード再設定メール致を送る
  clientsession:common.ClientSession,
  username:str="",
  email:str=""
) -> bool #送信できたか

await check_username(username:str,clientsession:common.ClientSession) -> str
await check_password(password:str,clientsession:common.ClientSession) -> str

#型ヒントつけてます vscodeとか使うとわかると思う
await total_site_stats(clientsession:common.ClientSession) -> dict
await monthly_site_traffic(clientsession:common.ClientSession) -> dict
await monthly_activity(clientsession:common.ClientSession) -> dict

#翻訳 音声
await translation(language:str,text:str,clientsession:common.ClientSession) -> str
await tts(language:str,text:str,type:Literal["male","female"],clientsession:common.ClientSession) -> bytes:
```

## 変換とか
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
