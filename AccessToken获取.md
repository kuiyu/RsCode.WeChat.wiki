注入IWeChatClient ,调用UseAppId("your appid")
```csharp
public class Demo
{
    WeChatOptions WeChatOptions;
	IWeChatClient wechat;
	public Demo(IWeChatClient _wechat)
	{
	   wechat=_wechat;
	   WeChatOptions=wechat.UseAppId("your appid");
	}
	
	public async Task<object> GetAccessTokenAsync()
	{
	  //  cgi-bin/token
      await wechat.SendAsync<AppAccessTokenResponse>(new AppAccessTokenRequest(WeChatOptions.AppId,WeChatOptions.AppSecret));

      // sns/oauth2
      await wechat.SendAsync<OAuthTokenResponse>(new OAuthTokenRequest(WeChatOptions.AppId,WeChatOptions.AppSecret));
	}
}
```