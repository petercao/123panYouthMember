# 123 云盘会员青春版 - API 文档

## 概述

123 云盘会员青春版是一个基于 JavaScript 的用户脚本，用于修改 123 云盘的用户界面，显示会员身份信息并提供增强功能。本文档详细介绍了所有公共 API、函数和组件的使用方法。

## 目录

- [配置对象](#配置对象)
- [核心函数](#核心函数)
- [XMLHttpRequest 拦截器](#xmlhttprequest-拦截器)
- [Fetch 拦截器](#fetch-拦截器)
- [DOM 操作函数](#dom-操作函数)
- [工具函数](#工具函数)
- [使用示例](#使用示例)

## 配置对象

### user 配置对象

主要的配置对象，包含所有可自定义的设置项。

```javascript
var user = {
    // 基础功能开关
    vip: 1,        // 开启会员修改（总开关）
    svip: 1,       // 显示为超级会员
    pvip: 1,       // 显示为长期会员
    ad: 1,         // 关闭广告（仅 SVIP 有效）
    
    // 用户信息自定义
    name: "百闻不如一见",                    // 自定义用户名
    photo: "https://cdn.auth0.com/avatars/bw.png", // 自定义头像URL
    mail: "",      // 自定义邮箱（建议不改）
    phone: "",     // 自定义手机号（建议不改）
    id: "",        // 自定义用户ID（建议不改）
    
    // 会员设置
    level: 128,    // 成长容量等级（最高128级）
    endtime: 253402185600, // 会员过期时间（Unix时间戳）
    
    // 调试选项
    debug: 0       // 调试信息显示级别
};
```

#### 配置项说明

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `vip` | Number | 1 | 会员修改总开关，0=关闭，1=开启 |
| `svip` | Number | 1 | 显示为超级会员，0=普通VIP，1=超级VIP |
| `pvip` | Number | 1 | 显示为长期会员，0=临时会员，1=永久会员 |
| `ad` | Number | 1 | 关闭广告功能，0=显示广告，1=隐藏广告 |
| `name` | String | "百闻不如一见" | 自定义显示的用户名 |
| `photo` | String | URL | 自定义头像图片URL |
| `mail` | String | "" | 自定义邮箱地址（空字符串使用原账号） |
| `phone` | String | "" | 自定义手机号（空字符串使用原账号） |
| `id` | String | "" | 自定义用户ID（空字符串使用原账号） |
| `level` | Number | 128 | 成长容量等级，范围1-128 |
| `endtime` | Number | 253402185600 | 会员过期时间（Unix时间戳） |
| `debug` | Number | 0 | 调试级别：0=关闭，1=全部，2=基本，3=仅Header |

#### 时间戳参考值

```javascript
// 常用时间戳值
1638288000    // 2021-11-31 00:00:00 (123云盘上线时间)
2147483648    // 2038-01-19 11:14:08 (2038年问题)
253402185600  // 9999-12-31 00:00:00 (终极时间)
```

## 核心函数

### XMLHttpRequest 拦截器

脚本通过重写 `XMLHttpRequest.prototype.open` 方法来拦截和处理特定的API请求。

#### 拦截的API端点

1. **用户信息API** (`api/user/info`)
2. **用户报告API** (`user/report/info`)
3. **文件下载API** (`file/download_info`, `share/download/info`)
4. **批量下载API** (`file/batch_download_info`, `file/batch_download_share_info`)
5. **订单预支付API** (`order/prepayment`)
6. **用户验证API** (`user/get_vcode`, `user/modify_passport`, `get/mail_code`, `option/mail`)

#### 使用示例

```javascript
// 脚本会自动拦截这些请求，无需手动调用
// 当页面发起以下请求时，脚本会自动处理：
// - GET /api/user/info
// - GET /user/report/info
// - POST /file/download_info
// - POST /file/batch_download_info
```

### Fetch 拦截器

脚本重写了全局 `fetch` 函数来屏蔽数据收集请求。

```javascript
// 自动屏蔽包含以下关键词的请求：
// - 'web_logs'
// - 'metrics'
```

## DOM 操作函数

### waitForKeyElements

等待指定DOM元素出现并执行回调函数的工具函数。

#### 函数签名

```javascript
function waitForKeyElements(selectorElem, actionFunction, bWaitOnce, iframeSelector, controlKey)
```

#### 参数说明

| 参数 | 类型 | 说明 |
|------|------|------|
| `selectorElem` | String | CSS选择器，用于选择目标元素 |
| `actionFunction` | Function | 元素出现时执行的回调函数 |
| `bWaitOnce` | Boolean | 是否只执行一次 |
| `iframeSelector` | String | iframe选择器（可选） |
| `controlKey` | String | 控制键，用于管理任务（可选） |

#### 使用示例

```javascript
// 等待元素出现并修改内容
waitForKeyElements(
    ".frontend-layout-header > .frontend-layout-header-left > .frontend-layout-header-left-cdn",
    function(element) {
        if (element.data("replaced")) return;
        element.children(':first').text("感谢您使用会员青春版，喜欢的话就来给个 Star 吧~");
        element.data("replaced", true);
    },
    true
);
```

## 工具函数

### 请求头修改器

脚本重写了 `XMLHttpRequest.prototype.setRequestHeader` 方法来修改下载请求的请求头。

```javascript
// 自动将下载请求的 platform 请求头随机设置为 'android' 或 'ios'
// 用于绕过某些下载限制
```

### Base64 解码增强器

重写了全局 `atob` 函数，增强URL解码能力。

```javascript
// 自动尝试对输入进行 URL 解码，提高兼容性
unsafeWindow.atob = function (input) {
    try { 
        return originalAtob(decodeURIComponent(input)); 
    } catch { 
        return originalAtob(input); 
    }
};
```

## 使用示例

### 基础配置示例

```javascript
// 最简单的配置 - 只开启基础VIP功能
var user = {
    vip: 1,
    svip: 1,
    pvip: 0,
    ad: 1,
    debug: 0
};
```

### 完整自定义示例

```javascript
// 完整的自定义配置
var user = {
    // 功能开关
    vip: 1,        // 开启会员功能
    svip: 1,       // 显示为超级会员
    pvip: 1,       // 显示为永久会员
    ad: 1,         // 关闭广告
    
    // 个人信息
    name: "我的自定义用户名",
    photo: "https://example.com/my-avatar.jpg",
    mail: "",      // 保持原邮箱
    phone: "",     // 保持原手机号
    id: "",        // 保持原ID
    
    // 会员设置
    level: 64,     // 设置成长等级为64级
    endtime: 2147483648, // 设置到期时间为2038年
    
    // 调试
    debug: 1       // 开启完整调试信息
};
```

### 调试配置示例

```javascript
// 开发调试配置
var user = {
    vip: 1,
    svip: 1,
    pvip: 0,
    ad: 1,
    debug: 1,      // 显示所有调试信息
    name: "调试用户",
    level: 128
};
```

## 错误处理

脚本包含完善的错误处理机制：

1. **JSON解析错误处理**：自动捕获并处理API响应的JSON解析错误
2. **URL解码错误处理**：在Base64解码时提供容错机制
3. **请求拦截错误处理**：对数据收集请求进行屏蔽处理

## 兼容性

- **浏览器支持**：支持所有现代浏览器
- **用户脚本管理器**：兼容 Tampermonkey、Greasemonkey、Violentmonkey 等
- **123云盘版本**：支持当前所有123云盘域名变体

## 安全注意事项

1. **敏感信息保护**：建议不要修改邮箱、手机号、用户ID等敏感信息
2. **调试信息**：生产环境建议关闭调试功能（debug: 0）
3. **脚本来源**：请从官方渠道获取脚本，避免使用未经验证的版本

## 更新日志

- **v1.0.4.9**：当前版本，包含完整的会员功能模拟和下载增强
- 支持多种123云盘域名
- 增强的下载链接处理
- 完善的错误处理机制

## 技术支持

如遇到问题，请通过以下方式获取支持：

- GitHub Issues: [项目地址](https://github.com/hmjz100/123panYouthMember/issues)
- 脚本猫: [脚本页面](https://scriptcat.org/script-show-page/2385)

---

*本文档基于 123 云盘会员青春版 v1.0.4.9 编写*