# 微信H5营销页 × 企业微信客服 集成方案

## 快速开始

### 第一步：配置企业微信客服链接

在 `index.html` 顶部找到 `CONFIG` 对象，替换以下字段：

```js
var CONFIG = {
  // 1. 企业微信客服链接
  //    获取路径：企业微信管理后台 → 客服 → 客服账号 → 获取链接
  wecomKfUrl: 'https://work.weixin.qq.com/kfid/kfcXXXXXXXXXX',

  // 2. 企业 CorpId
  //    获取路径：企业微信管理后台 → 我的企业 → 企业信息
  wecomCorpId: 'YOUR_CORP_ID',

  // 3. 微信公众号 AppID（分享功能需要）
  wxAppId: 'YOUR_WX_APPID',

  // 4. 分享信息
  share: {
    title:  '您的分享标题',
    desc:   '分享描述文字',
    link:   window.location.href,
    imgUrl: '分享封面图URL（建议 300×300px）'
  }
};
```

---

## 企业微信客服跳转方案说明

### 核心原理

| 用户所处环境 | 跳转方式 | 效果 |
|---|---|---|
| 微信内置浏览器 | `location.href = kfUrl` | 弹出"打开企业微信"提示，点击即可进入客服会话 |
| 企业微信内置浏览器 | `location.href = kfUrl` | 直接在企业微信内打开客服 |
| 外部浏览器（Chrome等） | 跳转 + Toast 提示 | 部分 Android 可直接唤起，iOS 需在微信中打开 |

### 客服链接格式

```
https://work.weixin.qq.com/kfid/kfcXXXXXXXXXX
```

在**企业微信管理后台 → 客服 → 客服账号**中可找到并复制此链接。

---

## 微信分享配置（可选）

如需自定义分享卡片（标题、描述、封面图），需要：

### 1. 后端提供签名接口

```
GET /api/wx-signature?url=当前页面URL
Response:
{
  "appId": "wx...",
  "timestamp": 1714000000,
  "nonceStr": "random_string",
  "signature": "sha1_hash..."
}
```

### 2. 前端调用示例（修改 index.html 中的 `initWxJsSdk` 函数）

```js
function initWxJsSdk() {
  if (!isWeixin && !isWecom) return;
  
  fetch('/api/wx-signature?url=' + encodeURIComponent(location.href))
    .then(function(r) { return r.json(); })
    .then(function(data) {
      wx.config({
        debug:     false,
        appId:     data.appId,
        timestamp: data.timestamp,
        nonceStr:  data.nonceStr,
        signature: data.signature,
        jsApiList: ['updateAppMessageShareData', 'updateTimelineShareData']
      });

      wx.ready(function() {
        wx.updateAppMessageShareData({
          title:  CONFIG.share.title,
          desc:   CONFIG.share.desc,
          link:   CONFIG.share.link,
          imgUrl: CONFIG.share.imgUrl
        });
        wx.updateTimelineShareData({
          title:  CONFIG.share.title,
          link:   CONFIG.share.link,
          imgUrl: CONFIG.share.imgUrl
        });
      });
    });
}
```

### 3. 后端签名算法（Node.js 示例）

```js
const crypto = require('crypto');
const axios  = require('axios');

// 获取 access_token
async function getAccessToken(appId, secret) {
  const res = await axios.get(
    `https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=${appId}&secret=${secret}`
  );
  return res.data.access_token;
}

// 获取 jsapi_ticket
async function getJsapiTicket(accessToken) {
  const res = await axios.get(
    `https://api.weixin.qq.com/cgi-bin/ticket/getticket?access_token=${accessToken}&type=jsapi`
  );
  return res.data.ticket;
}

// 生成签名
function signWxConfig(ticket, url) {
  const nonceStr  = Math.random().toString(36).substr(2, 15);
  const timestamp = Math.floor(Date.now() / 1000);
  const str = `jsapi_ticket=${ticket}&noncestr=${nonceStr}&timestamp=${timestamp}&url=${url}`;
  const signature = crypto.createHash('sha1').update(str).digest('hex');
  return { nonceStr, timestamp, signature };
}
```

---

## 页面定制指南

### 修改主题色

```css
:root {
  --primary:      #1890FF;  /* 主色（蓝色） */
  --primary-dark: #096DD9;
  --gold:         #F5A623;  /* 强调色（金色，用于按钮） */
}
```

### 替换文案

| 位置 | 选择器 | 说明 |
|---|---|---|
| 主标题 | `.hero h1` | 首屏大标题 |
| 副标题 | `.hero-sub` | 首屏描述文字 |
| 数据统计 | `.hero-stat` | 三个统计数字 |
| 服务特色 | `.feature-item` | 四个服务卡片 |
| 顾问信息 | `.advisor-item` | 顾问姓名、职称、简介 |
| 客户评价 | `.testimonial-item` | 评价内容和用户信息 |
| 按钮文字 | `#ctaBtn` | 底部 CTA 按钮 |
| 弹窗文字 | `.modal-title` / `.modal-sub` | 弹窗标题和副标题 |

---

## 部署要求

- ✅ **必须使用 HTTPS**（微信授权和 JS-SDK 均要求）
- ✅ **域名需在公众号后台配置 JS 安全域名**（分享功能）
- ✅ **域名需在企业微信后台配置可信域名**（客服跳转）
- 推荐使用 CDN 加速静态资源

---

## 常见问题

**Q: 点击"立即咨询"没有跳转到企业微信？**  
A: 请检查 `wecomKfUrl` 是否已替换为真实链接，且链接格式正确。

**Q: 分享出去的卡片显示的是网页标题而不是自定义内容？**  
A: 需要完成 JS-SDK 签名配置，详见"微信分享配置"章节。

**Q: 在电脑端微信打开链接可以跳企业微信吗？**  
A: 可以，电脑端微信同样支持跳转企业微信客服。

**Q: 如何统计页面访问和按钮点击数据？**  
A: 可在 `jumpToWecom()` 和 `openConsultModal()` 函数中添加埋点代码，对接您的数据分析平台（如微信官方的"访问统计"或第三方 SDK）。
