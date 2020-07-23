使用步骤：

NuGet安装RsCode.WeChat 
1.引用RsCode.WeChat
2.配置
```//生成微信配置
services.AddLogging();
services.AddMemoryCache();
services.AddWeChat(); 
//使用中间件与微信通信
app.UseWeChat();```

http://yoursite.xx/weixin 微信公众号通信地址
http://yoursite.xx/wxmp   微信小程序通信地址


配置微信参数
`````

"Tencent": {
    "WeChat": {
      "AppId": "公众号appid",
      "AppSecret": "公众号secret",
      "Token": "公众号token",
      "EncodingAESKey": "公众号aeskey"
    },
    "WeMp": [
      {
        "AppId": "小程序appid",
        "AppSecret": "小程序secret",
        "Token": "小程序token",
        "EncodingAESKey": "小程序aeskey"
      }
    ]
  }


`````

