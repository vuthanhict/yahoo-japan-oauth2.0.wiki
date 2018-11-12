[Yahoo! ID連携 v2](https://developer.yahoo.co.jp/yconnect/v2/)

- register Yahoo! Japan ID
- register ClientID

[REGISTRATION](https://developer.yahoo.co.jp/yconnect/v2/registration.html)

Get `client_id` & `secret` from [アプリケーションの管理 (Application Management)](https://e.developer.yahoo.co.jp/dashboard/)
- `Client ID` = XXX (your_client_id)
- `Secret` = XXX (your_secret)
- `redirectURI `= xxxx (your_redirect_uri)

> NOTE: URLENCODEURL(redirectURI)


## Step 1: Authorization endpoint

クライアントがユーザーをAuthorizationエンドポイントへリダイレクトさせ、ユーザーの認証・認可を得るためのエンドポイントです。
ユーザーの認証状態・認可状態を判定し、適切なページへリダイレクトさせ、認可コードを返す機能を提供します。

Read more: [Authorizationエンドポイント](https://developer.yahoo.co.jp/yconnect/v2/authorization_code/authorization.html)


* URL: https://auth.login.yahoo.co.jp/yconnect/v2/authorization
* response_type = code
* client_id = {your_client_id}
* redirect_uri = {your_redirect_uri} // URLENCODEURL
* scope = openid%20profile%20email%20address
* state = <リクエストとコールバック間の検証用のランダムな文字列>

**state, nonceの生成アルゴリズムについて**

`十分な長さ（目安として32Byte以上）のランダムな文字列にしてください。数学関数やハッシュ関数を用いて英数字の文字列を生成する方法などがあります。`



