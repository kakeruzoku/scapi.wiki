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
    session = scapi.login("username","password") #ログイン
    me = await session.me()
    async for user in me.followers():
        print(user.username)

asyncio.run(main())
```