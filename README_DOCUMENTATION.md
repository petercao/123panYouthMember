# 123 云盘会员青春版 - 完整文档索引

## 概述

本文档是 123 云盘会员青春版项目的完整文档集合，包含了所有公共 API、函数、组件和使用指南的详细说明。

## 文档结构

### 📚 核心文档

1. **[API 文档](API_DOCUMENTATION.md)** - 完整的 API 参考
   - 配置对象详解
   - 核心函数说明
   - 拦截器功能
   - 使用示例

2. **[函数参考手册](FUNCTION_REFERENCE.md)** - 详细的函数文档
   - 函数签名和参数
   - 返回值说明
   - 使用示例
   - 错误处理

3. **[组件文档](COMPONENT_DOCUMENTATION.md)** - UI 组件和配置
   - 用户界面组件
   - 会员信息组件
   - 下载功能组件
   - 自定义组件

4. **[使用指南](USAGE_GUIDE.md)** - 完整的安装和使用教程
   - 系统要求
   - 安装步骤
   - 配置说明
   - 故障排除

## 快速开始

### 1. 安装脚本

```bash
# 方法一：通过 GitHub 直接安装
# 访问：https://github.com/hmjz100/123panYouthMember/raw/main/123%20云盘会员青春版.user.js

# 方法二：通过 ScriptCat 安装（国内用户）
# 访问：https://scriptcat.org/script-show-page/2385
```

### 2. 基础配置

```javascript
var user = {
    vip: 1,                    // 开启会员功能
    svip: 1,                   // 显示为超级会员
    pvip: 1,                   // 显示为长期会员
    ad: 1,                     // 关闭广告
    name: "我的用户名",         // 自定义用户名
    photo: "https://example.com/avatar.jpg", // 自定义头像
    level: 128,                // 成长等级
    endtime: 253402185600,     // 永久有效
    debug: 0                   // 关闭调试
};
```

### 3. 功能特性

- ✅ **会员身份模拟** - 显示 VIP/SVIP/长期会员标识
- ✅ **用户信息自定义** - 自定义用户名、头像、等级
- ✅ **下载功能增强** - 绕过下载限制，优化下载链接
- ✅ **广告屏蔽** - 关闭广告显示（SVIP 功能）
- ✅ **安全保护** - 保护敏感信息，屏蔽数据收集
- ✅ **调试支持** - 多级调试信息输出

## 主要功能

### 会员功能

| 功能 | 配置项 | 说明 |
|------|--------|------|
| 基础会员 | `vip: 1` | 显示 VIP 标识 |
| 超级会员 | `svip: 1` | 显示超级 VIP 标识 |
| 长期会员 | `pvip: 1` | 显示永久会员标识 |
| 广告屏蔽 | `ad: 1` | 关闭广告显示 |

### 用户信息自定义

| 字段 | 配置项 | 说明 |
|------|--------|------|
| 用户名 | `name` | 自定义显示名称 |
| 头像 | `photo` | 自定义头像 URL |
| 邮箱 | `mail` | 自定义邮箱地址 |
| 手机号 | `phone` | 自定义手机号码 |
| 用户ID | `id` | 自定义用户标识 |
| 成长等级 | `level` | 设置成长等级 (1-128) |

### 下载功能

- **单文件下载** - 自动优化下载链接
- **批量下载** - 拦截流量限制提示
- **请求头修改** - 随机化平台标识
- **链接处理** - 支持多种下载链接格式

## 技术架构

### 核心拦截器

```javascript
// XMLHttpRequest 拦截
XMLHttpRequest.prototype.open = function (method, url) {
    // 拦截特定 API 请求
    // 修改响应数据
};

// Fetch 拦截
fetch = async function (url, options) {
    // 屏蔽数据收集请求
};

// 请求头拦截
XMLHttpRequest.prototype.setRequestHeader = function (name, value) {
    // 修改下载请求头
};
```

### DOM 操作

```javascript
// 元素等待和操作
waitForKeyElements(selector, callback, once, iframe, key);

// 头部横幅修改
waitForKeyElements(".frontend-layout-header", function(element) {
    // 修改头部内容
});
```

### 数据处理

```javascript
// 用户信息修改
function modifyUserInfo(response, config) {
    // 设置 VIP 状态
    // 修改用户信息
    // 设置会员详情
}

// 下载链接处理
function processDownloadUrl(url) {
    // 解析下载链接
    // 优化下载参数
    // 返回处理后的链接
}
```

## 配置参考

### 完整配置示例

```javascript
var user = {
    // 基础功能开关
    vip: 1,                    // 会员功能总开关
    svip: 1,                   // 超级会员
    pvip: 1,                   // 长期会员
    ad: 1,                     // 广告屏蔽
    
    // 用户信息自定义
    name: "自定义用户名",       // 显示名称
    photo: "https://example.com/avatar.jpg", // 头像URL
    mail: "",                  // 邮箱（建议保持空）
    phone: "",                 // 手机号（建议保持空）
    id: "",                    // 用户ID（建议保持空）
    
    // 会员设置
    level: 128,                // 成长等级 (1-128)
    endtime: 253402185600,     // 过期时间（Unix时间戳）
    
    // 调试选项
    debug: 0                   // 调试级别 (0-3)
};
```

### 时间戳参考

```javascript
// 常用时间戳值
1638288000    // 2021-11-31 00:00:00 (123云盘上线)
1727539200    // 2024-09-28 00:00:00 (功能发布)
2147483648    // 2038-01-19 11:14:08 (2038年问题)
253402185600  // 9999-12-31 00:00:00 (永久有效)
```

## 兼容性

### 浏览器支持

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+

### 用户脚本管理器

- ✅ Tampermonkey
- ✅ Greasemonkey
- ✅ Violentmonkey
- ✅ ScriptCat

### 123云盘域名

- ✅ *.123pan.com
- ✅ *.123pan.cn
- ✅ *.123684.com
- ✅ *.123865.com
- ✅ *.123952.com
- ✅ *.123912.com

## 安全特性

### 数据保护

- 🔒 **敏感信息保护** - 自动拦截邮箱/手机号/ID修改操作
- 🔒 **数据收集屏蔽** - 屏蔽用户行为日志和性能指标收集
- 🔒 **安全提示** - 修改敏感信息时显示安全警告

### 错误处理

- 🛡️ **JSON解析容错** - 自动处理API响应解析错误
- 🛡️ **URL解码增强** - 增强Base64解码兼容性
- 🛡️ **请求拦截保护** - 安全拦截恶意请求

## 调试功能

### 调试级别

| 级别 | 输出内容 | 使用场景 |
|------|----------|----------|
| 0 | 无调试信息 | 生产环境 |
| 1 | 所有调试信息 | 开发调试 |
| 2 | 基本调试信息 | 问题排查 |
| 3 | 仅请求头修改 | 网络调试 |

### 调试信息格式

```javascript
// 用户信息修改调试
console.log("【123 云盘会员青春版】Hook XHR", 
    "\n请求地址:", url, 
    "\n原始回复:", originalResponse, 
    "\n修改回复:", modifiedResponse
);

// 下载链接处理调试
console.log("【123 云盘会员青春版】Hook XHR", 
    "\n请求地址:", url, 
    "\n原始回复:", originalResponse, 
    "\n修改回复:", modifiedResponse
);
```

## 常见问题

### Q: 脚本安装后没有效果？

**A**: 请检查：
1. 脚本是否已启用
2. 是否在支持的域名下
3. 清除浏览器缓存
4. 检查控制台错误

### Q: 如何自定义用户名和头像？

**A**: 修改配置：
```javascript
var user = {
    name: "您的用户名",
    photo: "https://example.com/avatar.jpg"
};
```

### Q: 为什么修改邮箱后无法支付？

**A**: 这是安全保护机制，建议保持：
```javascript
var user = {
    mail: "",   // 保持原邮箱
    phone: "",  // 保持原手机号
    id: ""      // 保持原ID
};
```

## 更新日志

### v1.0.4.9 (当前版本)

- ✅ 完整的会员功能模拟
- ✅ 用户信息自定义
- ✅ 下载功能增强
- ✅ 广告屏蔽功能
- ✅ 安全保护机制
- ✅ 多级调试支持
- ✅ 完善的错误处理

## 技术支持

### 获取帮助

- 📧 **GitHub Issues**: [项目 Issues 页面](https://github.com/hmjz100/123panYouthMember/issues)
- 💬 **ScriptCat 社区**: [脚本讨论页面](https://scriptcat.org/script-show-page/2385)
- 👨‍💻 **开发者**: [@hmjz100](https://github.com/hmjz100)

### 贡献代码

欢迎贡献代码和改进建议：

1. Fork 项目
2. 创建功能分支
3. 提交更改
4. 创建 Pull Request

## 许可证

本项目采用 **AGPL-3.0** 许可证，详见 [LICENSE](LICENSE) 文件。

---

## 文档导航

- 📖 [API 文档](API_DOCUMENTATION.md) - 完整的 API 参考
- 🔧 [函数参考](FUNCTION_REFERENCE.md) - 详细的函数文档  
- 🎨 [组件文档](COMPONENT_DOCUMENTATION.md) - UI 组件和配置
- 📚 [使用指南](USAGE_GUIDE.md) - 安装和使用教程

*本文档基于 123 云盘会员青春版 v1.0.4.9 编写，如有疑问请参考相关文档或联系开发者。*