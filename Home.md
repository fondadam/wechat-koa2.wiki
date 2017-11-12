```javascript
// config.js
module.exports = {
  "port": '8080',
  "token": "xxxx",
  "appID": "xxxx",
  "appSecret": "xxxx",
  "encodingAESKey": "xxxx",
  "apiDomain": "https://api.weixin.qq.com/",
  "accessTokenFilePath": "./static/access_token.json",
  // 图灵ApiKey
  "tulingApiKey": "65f46644fcc945eeb0c3ef55bf75b799",
  // 是否开启图灵机器人：1为开启，0为关闭
  "tulingActive": 0,
  // 管理员的openid
  "administrator": []
}
```

# API

```javascript
const Koa = require('koa')
const app = new Koa()

const Router = require('koa-router')
const router = new Router()

// 配置文件，如token、key之类的
const config = require('./config')
const Wechat = require('wechat-koa2')

const w = new Wechat(config)
```
### 实例方法

| 方法名 | 注释 |
| ------| ------ |
| serverVerify | 用于微信服务器校验 | 

```javascript
router.get('/', async(ctx) => {
  w.serverVerify(ctx)
})
```

| 方法名 | 注释 |
| ------| ------ |
| bodyParser | 因为koa无法正确解析微信post过来的body数据，所以需要`bodyparse`这个中间件，这里做了简单封装 | 
```javascript
app.use(w.bodyParser())
```

| 方法名 | 注释 |
| ------| ------ |
| aesEncoding | 用于微信消息加密 | 
| aesDecoding | 用于微信消息解密 | 
```javascript
// @return string 加密后的xml
w.aesEncoding(msgXML)

w.aesDecoding(msgXML).then(obj => {
  // @params object obj 解密后的对象
})
```
| 方法名 | 注释 |
| ------| ------ |
| getAccessToken | 异步获取access_token，并存储在当前`static/access_token.json`文件中 | 

```javascript
// @return string 加密后的xml
w.getAccessToken().then(accessToken => {
  // @params string accessToken
})
```

### 自定义菜单接口
| 方法名 | 注释 |
| ------| ------ |
| createMenu | 创建自定义菜单 | 
```javascript
// 自定义菜单配置
const menuConfig = require('./menu.json')

w.createMenu(menuConfig)
```

| 方法名 | 注释 |
| ------| ------ |
| getMenu | 查询自定义菜单 | 
```javascript
// @return Promise
w.getMenu(getMenu)
```

| 方法名 | 注释 |
| ------| ------ |
| getMenu | 删除所有自定义菜单(包括个性化菜单) | 
```javascript
// @return Promise
w.deleteMenu()
```

| 方法名 | 注释 |
| ------| ------ |
| getMenuConfig | 获取自定义菜单配置 （这里跟自定义菜单查询接口有些不同) |
 ```javascript
// @return Promise
w.getMenuConfig()
```

| 方法名 | 注释 |
| ------| ------ |
| createSpecialMenu | 创建个性化菜单(前提是要先创建有普通自定义菜单) |
```javascript
// 个性化菜单配置，具体请看微信官方文档
const menuConfig = require('./menu.json')

w.createSpecialMenu(menuConfig)
```

| 方法名 | 注释 |
| ------| ------ |
| deleteSpecialMenu | 删除个性化菜单 |

#### 消息监听注册
| 方法名 | 注释 |
| ------| ------ |
| onText | 监听 文本消息：text |
```javascript
w.onText(data => {
  // @params object data 微信服务器post过来经过解析后的数据 {'FromUserName': '...', 'ToUserName': '...'}
  // 当用户发送文本消息给公众号时会触发此回调函数
})

// 当有消息发送给公众号时，微信服务器会给我们设置好的URL post数据过来，在这里统一监听
router.post('/', async (ctx) => {
  await w.listening(ctx)
})
```
| 方法名 | 注释 |
| ------| ------ |
| onImage | 监听 图片消息：image |

| 方法名 | 注释 |
| ------| ------ |
| onVoice | 监听 语音消息：voice |

| 方法名 | 注释 |
| ------| ------ |
| onVideo | 监听 视频消息：video |

| 方法名 | 注释 |
| ------| ------ |
| onShortVideo | 监听 小视频消息：shortvideo |

| 方法名 | 注释 |
| ------| ------ |
| onLocation | 监听 地理位置消息：location |

| 方法名 | 注释 |
| ------| ------ |
| onFile | 监听 文件消息：file |

| 方法名 | 注释 |
| ------| ------ |
| onScan | 监听 二维码被扫描事件：scan |

| 方法名 | 注释 |
| ------| ------ |
| onTuling | 若开启了图灵机器人，监听该消息时，可做相应的特殊化处理，若不注册该监听方法，则会默认回复消息 |

| 方法名 | 注释 |
| ------| ------ |
| onClick | 监听 自定义菜单点击事件 click |

| 方法名 | 注释 |
| ------| ------ |
| onSubscribe | 监听 订阅事件 subscribe |

| 方法名 | 注释 |
| ------| ------ |
| onUnSubscribe | 监听取消订阅事件 unsubscribe |

| 方法名 | 注释 |
| ------| ------ |
| onTemplateFinish | 监听模板消息发送后返回的事件推送 |

### 消息回复

| 方法名 | 注释 |
| ------| ------ |
| replyText | 回复文本消息：text |
```javascript
w.onText(data => {
  // {toUser, fromUser, content}
  w.replyText({
  	toUser: data.FromUserName,
  	fromUser: data.ToUserName,
  	content: 'text...'
  })
})

router.post('/', async (ctx) => {
  await w.listening(ctx)
})
```
or
```javascript
router.post('/', async (ctx) => {
  await w.listening(ctx).then(data => {
  	// {toUser, fromUser, content}
    w.replyText({
      toUser: data.FromUserName,
      fromUser: data.ToUserName,
      content: 'text...'
    })
  })
})
```

| 方法名 | 注释 |
| ------| ------ |
| replyImage | 图片消息：image |
```javascript
// {toUser, fromUser, media_id}
w.replyImage({
  toUser: data.FromUserName,
  fromUser: data.ToUserName,
  media_id: 'test...'
})
```

| 方法名 | 注释 |
| ------| ------ |
| replyVoice | 语音消息：voice |
```javascript
// {toUser, fromUser, media_id}
w.replyVoice({
  toUser: data.FromUserName,
  fromUser: data.ToUserName,
  media_id: 'test...'
})
```

| 方法名 | 注释 |
| ------| ------ |
| replyVideo | 视频消息：video |
```javascript
// {toUser, fromUser, media_id, title, description}
w.replyVideo({
  toUser: data.FromUserName,
  fromUser: data.ToUserName,
  media_id: 'test...',
  title: 'title...',
  description: 'description...'
})
```
| 方法名 | 注释 |
| ------| ------ |
| replyMusic | 音乐消息： music |
```javascript
// {toUser, fromUser, title, description, music_url, hq_music_url, media_id}
w.replyMusic({
  toUser: data.FromUserName,
  fromUser: data.ToUserName,
  title, description, music_url, hq_music_url, media_id
})
```
| 方法名 | 注释 |
| ------| ------ |
| replyNews | 图文消息：news |
```javascript
// {toUser, fromUser, contentArr}
w.replyNews({
  toUser: data.FromUserName,
  fromUser: data.ToUserName,
  contentArr
})
```

### 素材管理
| 方法名 | 注释 |
| ------| ------ |
| tempUploadMedia | 新增临时素材 |
```javascript
// @params type string   eg: 'image', 'voide'
// @params filePath string 
// @return Promise
w.tempUploadMedia(type, filePath)
```

| 方法名 | 注释 |
| ------| ------ |
| tempGetMedia | 获取临时素材 |
```javascript
router.post('/', async (ctx) => {
  // @params media_id
  const res = await w.tempGetMedia('asdas214DS')
  // 这里根据微信返回的content-type设置成原样返回
  ctx.set({
    'content-type': res['content-type']
  })
  ctx.body = res.body
})
```

| 方法名 | 注释 |
| ------| ------ |
| addMaterialNews | 新增永久图文素材 |
```javascript
// @params data 可参考微信开发文档上post的数据结构
w.addMaterialNews(data)
```

| 方法名 | 注释 |
| ------| ------ |
| uploadReturnImageUrl | 上传图文消息内的图片获取URL |
```javascript
// @params string filePath 
w.uploadReturnImageUrl(filePath)
```

| 方法名 | 注释 |
| ------| ------ |
| uploadMaterial | 新增其他类型永久素材 |
```javascript
// @params string type
// @params string filePath
// @params object 可参考微信开发文档中的{title, description}
w.uploadMaterial(type, filepath, description)
```

| 方法名 | 注释 |
| ------| ------ |
| getMaterial | 获取永久素材 |
```javascript
// @params string media_id
w.getMaterial(media_id)
```

| 方法名 | 注释 |
| ------| ------ |
| delMaterial | 删除永久素材 |
```javascript
// @params string media_id
w.delMaterial(media_id)
```

| 方法名 | 注释 |
| ------| ------ |
| updateMaterialNews | 修改永久图文素材 |
```javascript
// @params data 可参考微信开发文档上post的数据结构
w.updateMaterialNews(data)
```

| 方法名 | 注释 |
| ------| ------ |
| getMaterialCount | 获取素材总数 |
```javascript
w.getMaterialCount().then(result => {
  // result  和微信服务器返回的数据一致
})
```

| 方法名 | 注释 |
| ------| ------ |
| getMaterialList | 获取素材列表 |
```javascript
w.getMaterialCount().then(result => {
  // result  和微信服务器返回的数据一致
})
```

### 客服消息
| 方法名 | 注释 |
| ------| ------ |
| addCustomer | 添加客服账号 |
```javascript
// @return Promise
w.addCustomer({kf_account, nickname, password})
```

| 方法名 | 注释 |
| ------| ------ |
| updateCustomer | 修改客服账号 |
```javascript
// @return Promise
w.updateCustomer({kf_account, nickname, password})
```

| 方法名 | 注释 |
| ------| ------ |
| delCustomer | 删除客服账号 |
```javascript
// @return Promise
w.delCustomer({kf_account, nickname, password})
```
| 方法名 | 注释 |
| ------| ------ |
| getAllCustomer | 获取所有客服账号 |
```javascript
// @return Promise
w.getAllCustomer()
```

| 方法名 | 注释 |
| ------| ------ |
| getAllOnlineCustomer | 获取所有当前在线的客服账号信息 |
```javascript
// @return Promise
w.getAllOnlineCustomer()
```

| 方法名 | 注释 |
| ------| ------ |
| toBindCustomer | 邀请绑定客服账号 |
```javascript
// 具体请看微信文档
// @return Promise
w.toBindCustomer({kf_account, invite_wx})
```

| 方法名 | 注释 |
| ------| ------ |
| getChatHistory | 获取客服聊天记录 |
```javascript
// 具体请看微信文档
// @return Promise
w.toBindCustomer({starttime, endtime, msgid, number})
```


| 方法名 | 注释 |
| ------| ------ |
| sendText | 客服消息，发送文字消息 |
```javascript
// @params string openid
// @params string text
w.sendText(openid, text)
```
| 方法名 | 注释 |
| ------| ------ |
| sendImage | 客服消息，发送image |
```javascript
// @params string openid
// @params string mediaId
w.sendImage(openid, mediaId)
```

| 方法名 | 注释 |
| ------| ------ |
| sendVoice | 客服消息，发送voice |
```javascript
// @params string openid
// @params string mediaId
w.sendVoice(openid, mediaId)
```
| 方法名 | 注释 |
| ------| ------ |
| sendVideo | 客服消息，发送video |
```javascript
// 所有参数都是string
w.sendVideo(openid, mediaId, thumbMediaId, title = 'title', description = 'description')
```

| 方法名 | 注释 |
| ------| ------ |
| sendMusic | 客服消息，发送music |
```javascript
// (thumb_media_id 必填 其他可选)
w.sendMusic(openid, thumb_media_id, {title, description, musicurl, hqmusicurl})
```

| 方法名 | 注释 |
| ------| ------ |
| sendNews | 发送图文消息  跳到外链|
```javascript
// @params string openid
// @params array articles
w.sendNews(openid, articles = [])
```

| 方法名 | 注释 |
| ------| ------ |
| sendMpNews | 发送图文，跳到微信内部素材 需要mediaId|
```javascript
// @params string openid
// @params string mediaId
w.sendMpNews(openid, mediaId)
```

### 模板消息
| 方法名 | 注释 |
| ------| ------ |
| setIndustry | 设置所属行业 |
```javascript
// 具体请看微信文档
w.setIndustry({industry_id1, industry_id2}).then(result => {
	// result...
})
```

| 方法名 | 注释 |
| ------| ------ |
| getIndustry | 获取设置的行业信息 |
```javascript
// 具体请看微信文档
w.getIndustry().then(result => {
	// result....
})
```

| 方法名 | 注释 |
| ------| ------ |
| getTemplateList | 获取模板列表 |
```javascript
// 具体请看微信文档
w.getTemplateList().then(result => {
	// result....
})
```


| 方法名 | 注释 |
| ------| ------ |
| delTemplate | 删除模板 |
```javascript
// 具体请看微信文档
// @params string template_id
w.getTemplateList(template_id).then(result => {
	// result....
})
```

| 方法名 | 注释 |
| ------| ------ |
| sendTemplate | 发送模板消息 |
```javascript
// @params data 具体请看微信文档里对post数据结构的要求
w.sendTemplate(data).then(result => {
	// result....
})
```

### 用户管理
| 方法名 | 注释 |
| ------| ------ |
| getUserInfo | 异步获取用户基本信息（包括UnionID机制） |
```javascript
// 具体请看微信文档里对post数据结构的要求
// 可选参数 lang
w.getUserInfo(openId, lang).then(result => {
	// result....
})
```
| 方法名 | 注释 |
| ------| ------ |
| updateRemark | 异步设置用户备注名 |
```javascript
// @params string openId
// @params string remark
w.updateRemark(openId, remark)
```


| 方法名 | 注释 |
| ------| ------ |
| createTag | 异步创建用户标签 |
```javascript
// @params object tag
// @return Promise
w.createTag(tag)
```
| 方法名 | 注释 |
| ------| ------ |
| getTagsList | 异步获取公众号已创建的标签 |
```javascript
w.getTagsList()
```

| 方法名 | 注释 |
| ------| ------ |
| updateTag | 异步编辑标签 |
```javascript
// @params object tag
// @return Promise
w.updateTag(tag)
```

| 方法名 | 注释 |
| ------| ------ |
| delTag | 异步删除标签 |
```javascript
// @params object tag
// @return Promise
w.delTag(tag)
```

| 方法名 | 注释 |
| ------| ------ |
| getTagUserList | 获取标签下粉丝列表 |
```javascript
// @params data 具体请求参数请查看微信官方文档
w.getTagUserList(data)
```

| 方法名 | 注释 |
| ------| ------ |
| getUserTagList | 异步获取用户身上的标签列表 |
```javascript
// @params data 具体请求参数请查看微信官方文档
w.getUserTagList(data)
```

### 账号管理
| 方法名 | 注释 |
| ------| ------ |
| createQRCode | 生成带参数的二维码 |
```javascript
router.get('/test', async ctx => {
  const res = await w.createQRCode({
      "expire_seconds": 88888,
      "action_name": 'QR_SCENE',
      "action_info": {
      scene: {
        scene_id: 333
      }
    }
  })
  ctx.set({
    'content-type': res['content-type']
  })
  ctx.body = res.body
})
```
| 方法名 | 注释 |
| ------| ------ |
| getShortUrl | 生成带参数的二维码 |
```javascript
// @params string longUrl
w.getShortUrl(longUrl).then(shortUrl => {
  // shortUrl...
})
```

### 图灵机器人
| 方法名 | 注释 |
| ------| ------ |
| setTulingActive | 是否开启图灵机器人，默认在config.js里控制 |
```javascript
// @params number  0是关闭， 1是开启
w.setTulingActive(active)
```




