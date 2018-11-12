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

**Javascript**

`Authorization URL = yahooAuthorizationEndpoint(state)`

Request GET: `Authorizatioin URL`

Response: `redirect_url/?state={}&code={code}`




## Step 2: Token endpoint (Tokenエンドポイント)
Read more: [(Tokenエンドポイント)](https://developer.yahoo.co.jp/yconnect/v2/authorization_code/token.html)

Using function `yconnectToken(String pCode, String pState)`

Response 
> {
  "access_token": "SlAV32hkKG",
  "token_type": "Bearer",
  "refresh_token": "8xLOxBtZp8",
  "expires_in": 3600,
  "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjFlOWdkazcifQ.ewogImlzcyI6ICJodHRwOi8vc2VydmVyLmV4YW1wbGUuY29tIiwKICJzdWIiOiAiMjQ4Mjg5NzYxMDAxIiwKICJhdWQiOiAiczZCaGRSa3F0MyIsCiAibm9uY2UiOiAibi0wUzZfV3pBMk1qIiwKICJleHAiOiAxMzExMjgxOTcwLAogImlhdCI6IDEzMTEyODA5NzAKfQ.ggW8hZ1EuVLuxNuuIJKX_V8a_OMXzR0EHR9R6jgdqrOOF4daGU96Sr_P6qJp6IcmD3HP99Obi1PRs-cwh3LO-p146waJ8IhehcwL7F09JdijmBqkvPeB2T9CJNqeGpe-gccMg4vfKjkM8FcGvnzZUN4_KSP0aAp1tOJ1zZwgjxqGByKHiOtX7TpdQyHE5lcMiKPXfEIQILVq0pc_E2DzL7emopWoaoZTF_m0_N0YzFC6g6EJbOEoRoSK5hoDalrcvRYLSrQAZZKflyuVCyixEoV9GfNQC3_osjzw2PAithfubEEBLuVVk4XUVrWOLrLl0nx7RkKU8NXNHq-rvKMzqg"
}



## Step 3: 属性取得API（UserInfoAPI）

Read more: [属性取得API（UserInfoAPI）](https://developer.yahoo.co.jp/yconnect/v2/userinfo.html)



***

[With PHP](http://fow.minim.ne.jp/?p=537)

[With Laravel](https://qiita.com/zaburo/items/25ebbb3d1b580a0df9f3)