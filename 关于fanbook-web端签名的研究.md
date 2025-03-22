之前我就在想，通过bot的/getMe接口可以获取到机器人的user token来连接websocket，那么就是说，这个机器人的usertoken可以操作user api？  

所以我后来就试了一下，将fb pc端的用户配置文件里面的token替换成机器人的usertoken：  
![image](https://github.com/user-attachments/assets/2eadeb1a-f4fc-4b08-a449-f36bc3e4a2d0)  
结果还真的可以用（除了ws不能连接以外），和普通用户没有太大区别。  

之后官方换了，白名单不能申请了，我新建了个机器人，并按照以上方法用pc端发消息，结果成功了  

那就是不是说明，白名单仅限制botapi，不限制userapi  

正好现在有新web端，并且不是用以往的flutter写的(会打包成wasm)，也没有怎么混淆，看起来非常好挖  

挖到以后测试了一下，发现只要更改请求参数就报签名错误，原来请求头还有个signature参数，就是签名  

之前有一个官方文档，有积分商城api的签名方法，但是我试了一下好像不行  
https://github.com/fanbook-open/fanbook-credit-bot-api/blob/main/docs/%E7%AD%BE%E5%90%8D%E8%A7%84%E5%88%99.md

准备挖签名之前，随便看了一下fb的分享页面  
https://fanbook.mobi/channel/open?guild_id=1&channel_id=1  
发现这里面竟然有web测试环境的url  
![image](https://github.com/user-attachments/assets/88f98d80-2db2-4c56-89d9-8e462fb19ddf)  
https://web-newtest.fanbook.cc  
进去看了一下，登录竟然收不到验证码。。。  

之后想去控制台看一下看，然后就发现了个天大的事情....  
![image](https://github.com/user-attachments/assets/f2c64afd-cd96-46fd-b9d2-e9c351592b72)  
卧槽测试环境里竟然没删map！！！  
然后我就发现有个测试第三方登录的页面  
![image](https://github.com/user-attachments/assets/fc603cad-7bd3-4a05-877e-6a6283e3b4bb)  
竟然可以直接登录  
![image](https://github.com/user-attachments/assets/6b1c202a-3066-4f77-949e-b7c5da3625c4)  
进去发个消息  
![image](https://github.com/user-attachments/assets/d648569e-5e92-41a6-ab30-f19898623155)  
好好好，源码一览无余  
![image](https://github.com/user-attachments/assets/968ae025-757a-46ef-8daa-c5ae04b0accb)  
为了方便，我们把map文件下载下来  
每一个js末尾都有一个  
```
//# sourceMappingURL=Index-CeIY1JKl.js.map
```
拼接`url/assets/{{ sourceMappingURL }}`即可下载到map文件  

下载到本地以后，还原即可(还原nodejs打包以后的map文件网上都有教程的)  
源码到手，接下来就简单了  
![image](https://github.com/user-attachments/assets/565dd7df-e7a0-4df5-9b0a-dc27086dcd2b)  

搜一下签名字段`signature`  
![image](https://github.com/user-attachments/assets/84f99e7e-1a75-4667-bc04-ba8e86ef2728)  

很显然，签名过程一览无余  
```ts
import { AxiosInstance } from 'axios'
import { sortBy } from 'lodash-es'
import md5 from 'md5'
import { v4 as uuidv4 } from 'uuid'
import StateUtils from '../../utils/StateUtils'

const { FANBOOK_SECRET: appSecret, FANBOOK_KEY: appKey, FANBOOK_PLATFORM: platform } = import.meta.env

interface CommonFields {
  Nonce: string
  Timestamp: number
  Authorization?: string
  AppKey: string
  RequestBody?: string
  Platform: 'web'
}

function fixedEncodeURIComponent(str: string) {
  return encodeURIComponent(str).replace(/[!'()*]/g, function (c) {
    return '%' + c.charCodeAt(0).toString(16).toUpperCase()
  })
}

export function getSignature(signatureMap: CommonFields): string {
  let chain = sortBy(Object.entries(signatureMap), ([k]) => k)
    .map(([k, v]) => `${k}=${v}`)
    .join('&')
  chain = chain + '&' + appSecret
  const signature = fixedEncodeURIComponent(chain)
  return md5(signature)
}

export default function registerSignatureInterceptor(instance: AxiosInstance) {
  instance.interceptors.request.use(
    config => {
      // 如果是重试，data 会变成字符串，因此不做重新签名了
      // eslint-disable-next-line @typescript-eslint/ban-ts-comment
      // @ts-ignore
      if (config['axios-retry']?.retryCount) {
        return config
      }
      const authorization = StateUtils.localUser?.sign ?? ''
      const common: CommonFields = {
        Nonce: uuidv4(),
        Timestamp: Date.now(),
        Authorization: authorization,
        AppKey: appKey,
        Platform: platform as never,
      }

      for (const k in common) {
        config.headers[k] = common[k as keyof CommonFields]
      }

      if (config.data) {
        config.data.transaction = uuidv4()
        common.RequestBody = JSON.stringify(config.data)
      } else {
        common.RequestBody = ''
      }
      config.headers.set('signature', getSignature(common))
      return config
    },
    function (error) {
      return Promise.reject(error)
    }
  )
}
```  

这不就行了嘛，现在还缺个`appSecret`和`appKey`，我们只能去正式环境里面拿  
根据源码，我们在正式环境的js里面搜一下`AppKey`  
![image](https://github.com/user-attachments/assets/39626dce-4120-4d5c-b065-45af4e569f12)  
就是这个`oz`，得到appkey是`ww0qqc0UHMsFtDUhGbh0`，接着找`appSecret`  
往上一翻...  
```js
const nz = {
    BASE_URL: window.__dynamic_base__ + "/",
    CLIENT_HDSJ_CUSTOMIZED_FLAG: "false",
    DEV: !1,
    FANBOOK_API_HOST: "/api/a1",
    FANBOOK_APP_STORE_URL: "https://apps.apple.com/cn/app/fanbook/id1516233977",
    FANBOOK_AUTH_PREFIX: "https://oauth.fanbook.cn",
    FANBOOK_BUILD_NUMBER: "1107",
    FANBOOK_CICD_ENV: "true",
    FANBOOK_CIRCLE_SHARE_PREFIX: "https://fanbook.mobi",
    FANBOOK_COMPLAINTS_URL: "/reportServer.html",
    FANBOOK_DLOG_URL: "https://jdlog-fb.uu.cc/",
    FANBOOK_ENV: "",
    FANBOOK_FEEDBACK_URL: "/feedback.html",
    FANBOOK_GUILD_HOST: "/api/guild",
    FANBOOK_KEY: "ww0qqc0UHMsFtDUhGbh0",
    FANBOOK_MEMBER_HOST: "/api/member",
    FANBOOK_OFFICIAL_DOWNLOAD_URL: "https://fb-cdn.fanbook.mobi/fanbook-mobi/official_download.json",
    FANBOOK_PLATFORM: "web",
    FANBOOK_PROD: "true",
    FANBOOK_PROTOCOL_PREFIX: "https://fanbook.cn",
    FANBOOK_QUESTION_SHARE_PREFIX: "https://question.fanbook.cn",
    FANBOOK_SECRET: "dJcPo1dQHeMgDn1s8MQr",
    FANBOOK_SENTRY_AUTH_TOKEN: "2eef91639f594e10bcbade557456cbc5e82b9615bcfa42e18f66caf3604eda40",
    FANBOOK_SENTRY_DSN: "https://85905b665196447b89c4bdbb2f999b12@botsentry.fanbook.mobi/7",
    FANBOOK_SENTRY_ORG: "sentry",
    FANBOOK_SENTRY_PROJECT: "fanbook-web",
    FANBOOK_SENTRY_URL: "https://botsentry.fanbook.mobi",
    FANBOOK_SHARE_HOST: "https://share.fanbook.cc",
    FANBOOK_VERSION: "2.0.3",
    FANBOOK_WEBSITE: "https://fanbook.mobi",
    FANBOOK_WEB_RELEASE: "20250114151310_develop_a8a37fa8_1107",
    FANBOOK_WS_HOST: "web-gw.fanbook.cn",
    FANBOOK_ZEGO_APP_ID: "2027183077",
    LEGACY: !1,
    MODE: "production",
    PROD: !0,
    SSR: !1
}
```  
这不是都写里面了吗，开发害怕我不会签名吗？  

app_key：ww0qqc0UHMsFtDUhGbh0  
app_secret：dJcPo1dQHeMgDn1s8MQr  
platform：web  
至此，随便签名