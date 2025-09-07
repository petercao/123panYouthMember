# 123 云盘会员青春版 - 组件文档

## 概述

本文档详细介绍了 123 云盘会员青春版脚本中所有 UI 组件、配置选项和自定义功能的使用方法。

## 目录

- [用户界面组件](#用户界面组件)
- [会员信息组件](#会员信息组件)
- [下载功能组件](#下载功能组件)
- [广告控制组件](#广告控制组件)
- [调试组件](#调试组件)
- [自定义组件](#自定义组件)

## 用户界面组件

### 头部横幅组件

脚本会修改 123 云盘页面头部的横幅内容，显示感谢信息并提供 GitHub 链接。

#### 组件位置

```css
.frontend-layout-header > .frontend-layout-header-left > .frontend-layout-header-left-cdn
```

#### 默认行为

- **文本内容**: "感谢您使用会员青春版，喜欢的话就来给个 Star 吧~"
- **按钮文本**: "Github"
- **按钮链接**: https://github.com/hmjz100/123panYouthMember

#### 自定义配置

```javascript
// 可以通过修改脚本代码来自定义横幅内容
waitForKeyElements(".frontend-layout-header > .frontend-layout-header-left > .frontend-layout-header-left-cdn", (element) => {
    if (element.data("replaced")) return;
    
    // 自定义文本内容
    element.children(':first').text("您的自定义感谢信息");
    
    // 自定义按钮
    let elemclone = element.find(".frontend-layout-header-left-cdn-button").clone();
    elemclone.contents().filter((_, n) => n.nodeType === 3 && $.trim(n.nodeValue)).first().get(0).nodeValue = '自定义按钮';
    elemclone.off("click").on("click", function () {
        window.open("https://your-custom-link.com", "_blank");
    });
    element.find(".frontend-layout-header-left-cdn-button").replaceWith(elemclone);
    
    element.data("replaced", true);
}, true);
```

#### 组件属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `data-replaced` | Boolean | 标记组件是否已被替换，防止重复处理 |

## 会员信息组件

### VIP 状态显示

脚本会修改用户信息 API 的响应，在界面上显示 VIP 会员状态。

#### 配置选项

```javascript
var user = {
    vip: 1,        // 总开关：0=关闭，1=开启
    svip: 1,       // 超级会员：0=普通VIP，1=超级VIP
    pvip: 1,       // 长期会员：0=临时会员，1=永久会员
};
```

#### 会员等级映射

| 配置值 | 显示效果 | 说明 |
|--------|----------|------|
| `vip: 0` | 普通用户 | 不显示任何会员标识 |
| `vip: 1, svip: 0, pvip: 0` | VIP会员 | 显示基础VIP标识 |
| `vip: 1, svip: 1, pvip: 0` | 超级VIP | 显示超级VIP标识 |
| `vip: 1, svip: 1, pvip: 1` | 长期VIP | 显示永久会员标识 |

#### 会员信息数据结构

```javascript
// 修改后的用户信息数据结构
{
    data: {
        Vip: true,                    // VIP状态
        VipLevel: 3,                  // VIP等级 (1=VIP, 2=SVIP, 3=长期VIP)
        VipExpire: "9999-12-31 00:00:00", // 过期时间
        IsShowAdvertisement: false,   // 广告显示状态
        UserVipDetail: {
            VipCode: 3,               // VIP代码
            UserVipDetailInfos: [     // VIP详情信息
                {
                    VipDesc: '青春创始包',
                    TimeDesc: ' 2021-11-31 生效',
                },
                {
                    VipDesc: '衣食所系包', 
                    TimeDesc: ' 2024-09-28 生效',
                },
                {
                    VipDesc: 'SVIP会员',
                    TimeDesc: ' 9999-12-31 到期',
                    IsUse: true,
                    endTime: 253402185600,
                    EndTime: 253402185600,
                    StartTime: 1638288000
                }
            ],
            UserPermanentVIPDetailInfos: [  // 长期VIP信息（仅pvip=1时）
                {
                    VipDesc: "长期VIP会员",
                    TimeDesc: " 永久有效",
                    IsUse: true
                }
            ]
        }
    }
}
```

### 用户信息自定义

#### 可自定义字段

```javascript
var user = {
    name: "自定义用户名",                    // 显示名称
    photo: "https://example.com/avatar.jpg", // 头像URL
    mail: "custom@example.com",              // 邮箱地址
    phone: "13800138000",                    // 手机号码
    id: "123456789",                         // 用户ID
    level: 128,                              // 成长等级
};
```

#### 字段映射

| 配置字段 | API字段 | 说明 |
|----------|---------|------|
| `name` | `Nickname` | 用户显示名称 |
| `photo` | `HeadImage` | 用户头像URL |
| `mail` | `Mail` | 用户邮箱地址 |
| `phone` | `Passport` | 用户手机号码（数字类型） |
| `id` | `UID` | 用户唯一标识（数字类型） |
| `level` | `GrowSpaceAddCount` | 成长容量等级（数字类型） |

#### 使用示例

```javascript
// 基础用户信息自定义
var user = {
    vip: 1,
    svip: 1,
    pvip: 0,
    name: "我的用户名",
    photo: "https://cdn.example.com/avatar.png",
    level: 64
};

// 完整用户信息自定义
var user = {
    vip: 1,
    svip: 1, 
    pvip: 1,
    name: "超级用户",
    photo: "https://example.com/super-avatar.jpg",
    mail: "super@example.com",
    phone: "13900139000",
    id: "999999999",
    level: 128,
    endtime: 253402185600
};
```

## 下载功能组件

### 单文件下载增强

脚本会拦截单文件下载请求，修改下载链接以绕过限制。

#### 支持的API端点

- `file/download_info` - 个人文件下载
- `share/download/info` - 分享文件下载

#### 下载链接处理流程

```javascript
// 1. 检测下载链接类型
if (origURL.origin.includes("web-pro")) {
    // 处理 web-pro 类型链接
    // 解密参数 -> 修改参数 -> 重新编码
} else {
    // 处理其他类型链接
    // 重定向到 web-pro2 下载服务
}
```

#### 配置选项

```javascript
// 下载功能无需额外配置，脚本自动处理
// 但可以通过调试模式查看处理过程
var user = {
    debug: 1  // 开启调试查看下载链接处理过程
};
```

### 批量下载处理

#### 支持的API端点

- `file/batch_download_info` - 个人文件批量下载
- `file/batch_download_share_info` - 分享文件批量下载

#### 错误拦截

脚本会拦截以下错误并显示友好提示：

```javascript
// 拦截的错误代码
5113  // 下载流量超限
5114  // 下载流量超限

// 拦截的错误消息
"下载流量已超出"  // 包含此文本的错误消息
```

#### 错误处理响应

```javascript
{
    code: 400,
    message: "请不要多选文件！服务器不允许免费使用打包下载，已为您拦截支付窗口（123 云盘会员青春版）",
    data: null
}
```

## 广告控制组件

### 广告屏蔽功能

#### 配置选项

```javascript
var user = {
    ad: 1  // 0=显示广告，1=隐藏广告（仅SVIP有效）
};
```

#### 实现原理

通过修改用户信息 API 响应中的 `IsShowAdvertisement` 字段：

```javascript
if (user.ad === 1) {
    res.data.IsShowAdvertisement = false;
}
```

#### 使用示例

```javascript
// 开启广告屏蔽
var user = {
    vip: 1,
    svip: 1,  // 必须是SVIP才能屏蔽广告
    ad: 1     // 屏蔽广告
};

// 关闭广告屏蔽
var user = {
    vip: 1,
    svip: 1,
    ad: 0     // 显示广告
};
```

## 调试组件

### 调试信息输出

#### 配置选项

```javascript
var user = {
    debug: 0  // 0=关闭，1=全部，2=基本，3=仅Header
};
```

#### 调试级别说明

| 级别 | 输出内容 | 使用场景 |
|------|----------|----------|
| 0 | 无调试信息 | 生产环境 |
| 1 | 所有调试信息 | 开发调试 |
| 2 | 基本调试信息 | 问题排查 |
| 3 | 仅请求头修改信息 | 网络调试 |

#### 调试信息格式

```javascript
// 用户信息修改调试
console.log("【123 云盘会员青春版】Hook XHR", 
    "\n请求地址:", url, 
    "\n原始回复:", oriRes, 
    "\n修改回复:", res
);

// 下载链接处理调试
console.log("【123 云盘会员青春版】Hook XHR", 
    "\n请求地址:", url, 
    "\n原始回复:", oriRes, 
    "\n修改回复:", res
);

// 请求头修改调试
console.log("【123 云盘会员青春版】Hook XHR", 
    "\n请求地址:", url, 
    "\n请求头项:", { [oriResName]: oriResValue }, 
    "\n修改头项:", { [resName]: resValue }
);
```

#### 使用示例

```javascript
// 开发环境调试配置
var user = {
    vip: 1,
    svip: 1,
    debug: 1  // 显示所有调试信息
};

// 生产环境配置
var user = {
    vip: 1,
    svip: 1,
    debug: 0  // 关闭调试信息
};
```

## 自定义组件

### 会员过期时间组件

#### 配置选项

```javascript
var user = {
    endtime: 253402185600  // Unix时间戳
};
```

#### 时间戳参考

```javascript
// 常用时间戳值
1638288000    // 2021-11-31 00:00:00 (123云盘上线时间)
1727539200    // 2024-09-28 00:00:00 (功能发布时间)
2147483648    // 2038-01-19 11:14:08 (2038年问题)
253402185600  // 9999-12-31 00:00:00 (终极时间)
```

#### 时间显示格式

```javascript
// 普通会员过期时间
VipExpire: "9999-12-31 00:00:00"

// 长期会员过期时间
VipExpire: "永久有效"
```

### 成长等级组件

#### 配置选项

```javascript
var user = {
    level: 128  // 成长等级，范围 1-128
};
```

#### 等级说明

- **范围**: 1-128
- **默认值**: 128（最高等级）
- **用途**: 影响存储容量显示

#### 使用示例

```javascript
// 设置不同等级
var user = {
    level: 1,    // 最低等级
    level: 64,   // 中等等级
    level: 128   // 最高等级
};
```

## 安全组件

### 敏感信息保护

#### 受保护的字段

```javascript
var user = {
    mail: "",   // 建议保持空字符串
    phone: "",  // 建议保持空字符串  
    id: ""      // 建议保持空字符串
};
```

#### 保护机制

当修改敏感信息时，脚本会拦截相关操作：

```javascript
// 拦截的操作
- 订单预支付 (order/prepayment)
- 用户验证码获取 (user/get_vcode)
- 护照修改 (user/modify_passport)
- 邮箱验证码 (get/mail_code)
- 邮箱操作 (option/mail)
```

#### 拦截响应

```javascript
{
    code: 400,
    message: "为确保账户安全，修改任意一个关键数据（邮箱、手机号、ID）后，将禁止执行本操作（123 云盘会员青春版）",
    data: null
}
```

### 数据收集屏蔽

#### 屏蔽的请求

```javascript
// 自动屏蔽包含以下关键词的请求
- 'web_logs'    // 用户行为日志
- 'metrics'     // 性能指标数据
```

#### 屏蔽响应

```javascript
// 抛出错误
throw new Error('【123 云盘会员青春版】已屏蔽此数据收集器');
```

## 组件集成

### 完整配置示例

```javascript
// 生产环境配置
var user = {
    // 基础功能
    vip: 1,        // 开启会员功能
    svip: 1,       // 超级会员
    pvip: 1,       // 长期会员
    ad: 1,         // 屏蔽广告
    
    // 用户信息
    name: "我的用户名",
    photo: "https://example.com/avatar.jpg",
    mail: "",      // 保持原邮箱
    phone: "",     // 保持原手机号
    id: "",        // 保持原ID
    
    // 会员设置
    level: 128,    // 最高等级
    endtime: 253402185600, // 永久有效
    
    // 调试
    debug: 0       // 关闭调试
};
```

### 开发环境配置

```javascript
// 开发调试配置
var user = {
    vip: 1,
    svip: 1,
    pvip: 0,
    ad: 1,
    name: "调试用户",
    photo: "https://example.com/debug-avatar.jpg",
    level: 64,
    endtime: 2147483648,
    debug: 1  // 开启完整调试
};
```

## 组件兼容性

### 浏览器支持

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### 用户脚本管理器

- Tampermonkey
- Greasemonkey
- Violentmonkey
- ScriptCat

### 123云盘域名

- *.123pan.com
- *.123pan.cn
- *.123684.com
- *.123865.com
- *.123952.com
- *.123912.com

---

*本文档基于 123 云盘会员青春版 v1.0.4.9 编写*