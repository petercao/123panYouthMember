# 123 云盘会员青春版 - 函数参考手册

## 概述

本文档详细介绍了 123 云盘会员青春版脚本中所有公共函数的参数、返回值、使用方法和示例。

## 目录

- [核心拦截函数](#核心拦截函数)
- [DOM 操作函数](#dom-操作函数)
- [工具函数](#工具函数)
- [事件处理函数](#事件处理函数)
- [数据处理函数](#数据处理函数)

## 核心拦截函数

### XMLHttpRequest.prototype.open (重写)

重写了原生 XMLHttpRequest 的 open 方法，用于拦截和处理特定的 API 请求。

#### 函数签名

```javascript
XMLHttpRequest.prototype.open = function (method, url)
```

#### 参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `method` | String | HTTP 请求方法 (GET, POST, etc.) |
| `url` | String | 请求的 URL 地址 |

#### 返回值

- **类型**: `undefined`
- **说明**: 无返回值，但会修改请求的响应数据

#### 功能说明

此函数会拦截以下类型的请求：

1. **用户信息请求** (`api/user/info`)
2. **用户报告请求** (`user/report/info`) 
3. **文件下载请求** (`file/download_info`, `share/download/info`)
4. **批量下载请求** (`file/batch_download_info`, `file/batch_download_share_info`)
5. **订单预支付请求** (`order/prepayment`)
6. **用户验证请求** (`user/get_vcode`, `user/modify_passport`, `get/mail_code`, `option/mail`)

#### 使用示例

```javascript
// 脚本会自动拦截，无需手动调用
// 当页面发起请求时，脚本会自动处理响应数据

// 例如：页面发起用户信息请求
// GET /api/user/info
// 脚本会自动修改响应，添加 VIP 信息
```

### fetch (重写)

重写了全局 fetch 函数，用于屏蔽数据收集请求。

#### 函数签名

```javascript
fetch = async function (url, options)
```

#### 参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `url` | String | 请求的 URL 地址 |
| `options` | Object | fetch 请求选项（可选） |

#### 返回值

- **类型**: `Promise<Response>`
- **说明**: 返回原始 fetch 的结果，或抛出错误

#### 功能说明

屏蔽包含以下关键词的请求：
- `web_logs`
- `metrics`

#### 使用示例

```javascript
// 脚本会自动拦截，以下请求会被屏蔽：
fetch('/api/web_logs', { method: 'POST' })
// 抛出错误: "【123 云盘会员青春版】已屏蔽此数据收集器"

fetch('/api/metrics', { method: 'GET' })
// 抛出错误: "【123 云盘会员青春版】已屏蔽此数据收集器"
```

### XMLHttpRequest.prototype.setRequestHeader (重写)

重写了 setRequestHeader 方法，用于修改下载请求的请求头。

#### 函数签名

```javascript
XMLHttpRequest.prototype.setRequestHeader = function (resName, resValue)
```

#### 参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `resName` | String | 请求头名称 |
| `resValue` | String | 请求头值 |

#### 返回值

- **类型**: `undefined`
- **说明**: 无返回值，但会修改请求头值

#### 功能说明

对于下载请求，自动将 `platform` 请求头随机设置为 `android` 或 `ios`。

#### 使用示例

```javascript
// 脚本会自动处理，无需手动调用
// 当设置下载请求的 platform 请求头时：
xhr.setRequestHeader('platform', 'web');
// 实际发送的请求头可能是：
// platform: android 或 platform: ios
```

## DOM 操作函数

### waitForKeyElements

等待指定 DOM 元素出现并执行回调函数的工具函数。

#### 函数签名

```javascript
function waitForKeyElements(selectorElem, actionFunction, bWaitOnce, iframeSelector, controlKey)
```

#### 参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `selectorElem` | String | 是 | CSS 选择器，用于选择目标元素 |
| `actionFunction` | Function | 是 | 元素出现时执行的回调函数 |
| `bWaitOnce` | Boolean | 否 | 是否只执行一次，默认 false |
| `iframeSelector` | String | 否 | iframe 选择器，用于在 iframe 中查找元素 |
| `controlKey` | String | 否 | 控制键，用于管理任务，自动生成 |

#### 返回值

- **类型**: `undefined`
- **说明**: 无返回值，但会设置 MutationObserver 监听 DOM 变化

#### 功能说明

使用 MutationObserver API 监听 DOM 变化，当指定元素出现时执行回调函数。支持 iframe 内元素查找和任务管理。

#### 使用示例

```javascript
// 基础用法 - 等待元素出现并修改内容
waitForKeyElements(
    ".user-info",
    function(element) {
        element.text("自定义用户信息");
    },
    true
);

// 高级用法 - 在 iframe 中查找元素
waitForKeyElements(
    ".target-element",
    function(element) {
        // 处理元素
        console.log("找到目标元素:", element);
    },
    false,
    "#my-iframe"
);

// 带控制键的用法
waitForKeyElements(
    ".dynamic-content",
    function(element) {
        if (element.data("processed")) return;
        element.data("processed", true);
        // 处理逻辑
    },
    true,
    null,
    "my-custom-key"
);
```

#### 回调函数参数

回调函数接收一个 jQuery 对象作为参数：

```javascript
function(element) {
    // element 是 jQuery 对象，包含找到的 DOM 元素
    console.log(element.length); // 元素数量
    console.log(element[0]);     // 原生 DOM 元素
}
```

## 工具函数

### atob (重写)

重写了全局 atob 函数，增强 Base64 解码能力。

#### 函数签名

```javascript
atob = function (input)
```

#### 参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `input` | String | 需要解码的 Base64 字符串 |

#### 返回值

- **类型**: `String`
- **说明**: 解码后的字符串

#### 功能说明

增强的 Base64 解码函数，会先尝试对输入进行 URL 解码，提高兼容性。

#### 使用示例

```javascript
// 脚本会自动处理，无需手动调用
// 当页面调用 atob 时：

// 原始调用
atob("SGVsbG8gV29ybGQ%3D");

// 脚本会先尝试 URL 解码，然后 Base64 解码
// 相当于：atob(decodeURIComponent("SGVsbG8gV29ybGQ%3D"))
// 结果: "Hello World"
```

## 事件处理函数

### XMLHttpRequest readystatechange 事件处理

脚本为不同类型的请求设置了 readystatechange 事件监听器。

#### 用户信息请求处理

```javascript
// 处理 /api/user/info 请求
this.addEventListener('readystatechange', function () {
    if (this.readyState === 4) {
        // 修改响应数据，添加 VIP 信息
        // 设置用户信息、会员等级、过期时间等
    }
});
```

#### 文件下载请求处理

```javascript
// 处理文件下载请求
this.addEventListener('readystatechange', async function () {
    if (this.readyState === 4 && this.status === 200) {
        // 修改下载链接，绕过限制
        // 处理 DownloadUrl 或 DownloadURL
    }
});
```

#### 批量下载请求处理

```javascript
// 处理批量下载请求
this.addEventListener('readystatechange', function () {
    if (this.readyState === 4 && this.status === 200) {
        // 修改下载链接
        // 拦截流量超限错误
    }
});
```

## 数据处理函数

### 响应数据修改

脚本包含多个数据处理函数，用于修改 API 响应：

#### 用户信息数据修改

```javascript
function modifyUserInfo(res, user) {
    // 设置 VIP 状态
    res.data.Vip = true;
    res.data.VipLevel = user.pvip ? 3 : user.svip ? 2 : 1;
    
    // 设置广告显示状态
    if (user.ad === 1) {
        res.data.IsShowAdvertisement = false;
    }
    
    // 设置会员过期时间
    if (user.endtime) {
        let vipEndTime = new Date(user.endtime * 1000);
        res.data.VipExpire = vipEndTime.toLocaleString();
    }
    
    // 设置用户信息
    if (user.name) res.data.Nickname = user.name;
    if (user.photo) res.data.HeadImage = user.photo;
    if (user.mail) res.data.Mail = user.mail;
    if (user.phone) res.data.Passport = Number(user.phone);
    if (user.id) res.data.UID = Number(user.id);
    if (user.level) res.data.GrowSpaceAddCount = Number(user.level);
    
    return res;
}
```

#### 下载链接处理

```javascript
function processDownloadUrl(originalUrl) {
    let origURL = new URL(originalUrl);
    let finalURL;
    
    if (origURL.origin.includes("web-pro")) {
        // 处理 web-pro 类型的链接
        let params = origURL.searchParams.get('params');
        try { 
            params = atob(params); 
        } catch { }
        try { 
            params = decodeURIComponent(params); 
        } catch { }
        
        let directURL = new URL(params, origURL.origin);
        directURL.searchParams.set('auto_redirect', 0);
        origURL.searchParams.set('params', btoa(directURL.href));
        finalURL = decodeURIComponent(origURL.href);
    } else {
        // 处理其他类型的链接
        origURL.searchParams.set('auto_redirect', 0);
        let newURL = new URL('https://web-pro2.123952.com/download-v2/ ', origURL.origin);
        newURL.searchParams.set('params', btoa(encodeURI(origURL.href)));
        newURL.searchParams.set('is_s3', 0);
        finalURL = decodeURIComponent(newURL.href);
    }
    
    return finalURL;
}
```

### 错误响应处理

```javascript
function createErrorResponse(errorCode, message) {
    return {
        code: errorCode,
        message: message,
        data: null
    };
}

// 使用示例
let errorResponse = createErrorResponse(
    400, 
    "为确保账户安全，修改任意一个关键数据（邮箱、手机号、ID）后，将禁止执行本操作（123 云盘会员青春版）"
);
```

## 调试函数

### 调试日志输出

```javascript
function debugLog(level, message, data) {
    if (user.debug === 1 || user.debug === 2) {
        console.log("【123 云盘会员青春版】", message, data);
    }
}

// 使用示例
debugLog(1, "Hook XHR", {
    url: url,
    originalResponse: oriRes,
    modifiedResponse: res
});
```

## 性能优化

### 任务管理器

`waitForKeyElements` 函数包含内置的任务管理器，用于优化性能：

```javascript
const manager = {
    observers: new WeakMap(),  // 使用 WeakMap 避免内存泄漏
    tasks: new Map(),          // 任务映射
    instanceCounter: 0         // 实例计数器
};
```

### 防重复执行

```javascript
// 防止脚本重复执行
let key = encodeURIComponent('123 云盘会员青春版:主代码');
if (window[key]) return;
window[key] = true;
```

## 错误处理

### 异常捕获

```javascript
try {
    res = JSON.parse(this.responseText);
    oriRes = JSON.parse(this.responseText);
} catch (e) {
    res = this.response;
    oriRes = this.response;
}
```

### 安全检查

```javascript
// 检查 unsafeWindow 是否存在
if (typeof unsafeWindow === 'undefined') {
    window.unsafeWindow = window;
}
```

## 最佳实践

1. **配置管理**: 使用 `user` 对象统一管理所有配置
2. **错误处理**: 所有关键操作都包含错误处理
3. **性能优化**: 使用 WeakMap 和任务管理避免内存泄漏
4. **调试支持**: 提供多级调试信息输出
5. **兼容性**: 支持多种用户脚本管理器和浏览器

---

*本文档基于 123 云盘会员青春版 v1.0.4.9 编写*