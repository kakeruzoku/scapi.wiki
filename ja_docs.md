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

# 見方
**使用すべきでない場合は説明が省略されることがあります。**
### クラス名
`scapi.クラス名(必要引数)` [継承しているクラス]
- `引数` (入力すべき型)[初期値(必須なら`-`)] 説明

クラスの説明

更新情報

- `クラス変数` 返り値の型 説明
```
関数名(引数)
```
関数の説明

更新情報
- `引数` (入力すべき型)[初期値(必須なら`-`)] 説明

戻り値:型 説明

# 定数
`scapi.__version__` str バージョン情報

`scapi.BIG`int でかめの数字 limitで最大数指定したい時に使う。

`scapi.empty_project_json` 空のプロジェクトJSON

# site API
## 通信

### 関数群
```py
scapi.create_ClientSession(inp)
```
Requestsクラスを作成します。
- `inp` (Any)[None] Requestsクラスがある可能性がある場合は入力します。

例外:
- `クラス名` 内容
戻り値:Requests 作成されたクラスか、inpで入力されたクラス。

### Response
`scapi.Response`

レスポンスを表す。

- `status_code` int ステータスコード
- `text` str 本文
- `headers` CIMultiDict[str] レスポンスヘッダー

```py
json()
```
jsonとしてloadする

戻り値:Dict/list/str/int/float/bool/None jsonのデータ

### Requests
`scapi.Requests` [aiohttp.ClientSession]

通信を簡単にするクラス。通常`ClientSession`と表記されます。

生成する場合は`scapi.create_ClientSession()`を実行してください。

- `[property] header` dict ヘッダー情報
- `[property] cookie` dict クッキー情報

```py
await get(url,*,data,json,timeout,params,header,cookie,check)
await post(...)
await put(...)
await delete(...)
```
リクエストを送信する

- `url` (str)[-] 送信したいURL
- `data` (Any)[None] メインデータ
- `json` (dict)[None] メインデータ(dataかjson片方指定可能)
- `timeout` (float)[None] タイムアウトまでの秒数
- `params` (dict)[None] パラメータ
- `header` (dict)[None] ヘッダー(Noneで`header`の情報が参照されます。)
- `cookie` (dict)[None] クッキー(Noneで`cookie`の情報が参照されます。)
- `check` (bool)[True] レスポンスをチェックするか。

例外:
- `HTTPError` 全体のエラー これ以降は↓は省略されます。
  - `ResponseError` レスポンスをチェックし、問題が起こった
    - `Unauthorized` 403か401
    - `TooManyRequests` 429
    - `HTTPNotFound` 404
    - `BadRequest` 400-499
    - `ServerError` 500-599
    - `BadResponse` レスポンスに `{"code":"BadRequest","message":""}` が含まれる
  - `HTTPFetchError` リクエスト中にエラーが起こった
  - `SessionClosed` セッションが閉じていた

これらのエラーは

戻り値:Response レスポンス
```py
await close()
```
セッションを閉じる **終了する前に全て閉じることを推奨します。**

## _BaseSiteAPI
`scapi._BaseSiteAPI` [ABC]

多くのオブジェクトが継承しています。
通常は`get_****`形式の関数から取得されるべきです。

- `raise_class`Class 取得に失敗した時の例外クラス
- `ClientSession`Requests 紐ずけられているRequestsオブジェクト
- `update_type`str 更新する時のプロトコルタイプ(getなど)
- `update_url`str 更新先URL
- `Session`Session 紐ずけられているScratchのセッション
- `_raw`dict データのrawが取れるかもしれない
- `[property] session_closed`bool セッションが閉じているか

```py
_BaseSiteAPI.update()
```
データを更新する

```py
_BaseSiteAPI._update_from_dict(data)
```
- `data` (dict)[-] 更新元データ
rawデータからデータを更新する

```py
_BaseSiteAPI.has_session()
```
セッションを持っていない場合に例外を送出する
例外:
- `NoSession` セッションがない

```py
await _BaseSiteAPI.session_close()
```
セッションを閉じる

```py
await _BaseSiteAPI.link_session(session,if_close)
```
- `session` (Session)[-] 紐づけたいセッション
- `if_close` (bool)[False] 現在の通信セッションを閉じるか

オブジェクトにセッションと通信セッション(`Requests`)を紐づける

## Session

### 関数
```py
await scapi.login(username,password)
```
- `username` (str)[-] ユーザー名
- `password` (str)[-] パスワード **ライブラリはパスワードを保存しません。**

Scratchにログインする。通信セッションは必ず作成されます。

例外:
- `LoginFailure` ログイン失敗
戻り値:Session ログインしたセッション

```py
await scapi.session_login(session_id)
```
- `session_id` (str)[-] セッションID

セッションIDからログインする。

例外:
- `SessionNotFound` ログイン失敗
戻り値:Session ログインしたセッション

### SessionStatus
`SessionStatus`

アカウントの状態を表します。

```py
confirm_email_banner:bool 
everything_is_totally_normal:bool 
gallery_comments_enabled:bool 
has_outstanding_email_confirmation:bool 
must_complete_registration:bool 
must_reset_password:bool 
project_comments_enabled:bool 
show_welcome:bool 
unsupported_browser_banner:bool 
userprofile_comments_enabled:bool 
with_parent_email:bool 

admin:bool 
educator:bool 
educator_invitee:bool 
invited_scratcher:bool 
mute_status:dict = {}
new_scratcher:bool 
scratcher:bool 
social:bool 
student:bool 

banned:bool 
birthMonth:int 
birthYear:int 
classroomId:int|None 
dateJoined:str 
email:str 
gender:str 
id:int 
should_vpn:bool 
thumbnailUrl:str 
token:str 
username:str 

joined_dt:datetime.datetime 
```

`scapi.Session` [_BaseSiteAPI]

Scratchのセッションを表す。

- `status` SessionStatus アカウントの状態
- `session_id` str セッションID
- `xtoken` str Xtoken
- `is_email_verified` bool メールが認証済みか
- `email` str メールアドレス
- `new_scratcher` bool New scratcherか
- `mute_status` dict ミュートの状態を表す(不明)
- `username` str ユーザー名
- `banned` bool banされているか(`True`になることのないように！)

```py
await Session.logout()
```
ログアウトして、セッション(Requestsの方)を閉じます。

```py
await Session.me()
```
自分自身のユーザーオブジェクトを取得します。

戻り値: User

```py
await Session.create_project(title,project_json,remix_id)
```
- `title` (str/None)[None] プロジェクトタイトル。Noneは`Untitled`
- `project_json` (dict/None)[None] プロジェクト情報。Noneで通常の空のプロジェクトを使う。
- `remix_id` (int/None)[None] リミックスしたい場合はIDを指定する

例外:
- `HTTPError` 通信に失敗した。

```py
await Session.get_project(project_id:int) -> Project
await Session.get_user(username:str) -> User
await Session.get_studio(studio_id:int) -> Studio
```
セッションに紐づけられたオブジェクトを作成します。詳細はそれぞれの`get_*****`へ。


# その他ツール
```py
scapi.split(raw, text_before, text_after)
```
文字の中からデータを探します。
- `raw` (str)[-] 入力
- `text_before` (str)[-] 取得したい文字列の手前の文字列
- `text_after` (str)[-] 取得したい文字列の後の文字列

戻り値:str/None 見つけた文字 見つからなかった場合はNone

```py
scapi.split_int(raw, text_before, text_after)
```
文字の中からデータを探し、intに変換します。
- `raw` (str)[-] 入力
- `text_before` (str)[-] 取得したい文字列の手前の文字列
- `text_after` (str)[-] 取得したい文字列の後の文字列

戻り値:int/None 見つけた値 見つからなかった場合や変換に失敗した場合はNone

```py
scapi.to_dt(text,default)
```
datetime.datetime に変換します。
- `text` (str)[-] 変換したいデータ
- `default` (datetime.datetime/None)[None] 失敗した時に返す値

戻り値:datetime.datetime/None 成功した場合はデータが、失敗した場合は`default`が返されます。
