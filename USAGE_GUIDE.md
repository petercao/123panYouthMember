# 123 云盘会员青春版 - 使用指南

## 概述

123 云盘会员青春版是一个功能强大的用户脚本，可以为 123 云盘用户提供会员功能体验。本指南将详细介绍如何安装、配置和使用这个脚本。

## 目录

- [系统要求](#系统要求)
- [安装步骤](#安装步骤)
- [基础配置](#基础配置)
- [高级配置](#高级配置)
- [功能使用](#功能使用)
- [常见问题](#常见问题)
- [故障排除](#故障排除)
- [更新维护](#更新维护)

## 系统要求

### 浏览器要求

- **Chrome**: 版本 60 或更高
- **Firefox**: 版本 55 或更高
- **Safari**: 版本 12 或更高
- **Edge**: 版本 79 或更高

### 用户脚本管理器

需要安装以下任一用户脚本管理器：

- **Tampermonkey** (推荐)
- **Greasemonkey**
- **Violentmonkey**
- **ScriptCat** (国内用户推荐)

### 操作系统

- Windows 10/11
- macOS 10.14+
- Linux (Ubuntu 18.04+)
- Android (通过支持用户脚本的浏览器)

## 安装步骤

### 方法一：通过 GitHub 安装

1. **安装用户脚本管理器**
   - 访问 [Tampermonkey 官网](https://www.tampermonkey.net/)
   - 根据浏览器类型下载并安装扩展

2. **获取脚本文件**
   - 访问 [GitHub 项目页面](https://github.com/hmjz100/123panYouthMember)
   - 点击 `123 云盘会员青春版.user.js` 文件
   - 点击 "Raw" 按钮获取原始文件

3. **安装脚本**
   - 用户脚本管理器会自动检测到脚本
   - 点击 "安装" 按钮完成安装

### 方法二：通过 ScriptCat 安装（国内用户）

1. **访问 ScriptCat**
   - 打开 [ScriptCat 官网](https://scriptcat.org/)
   - 搜索 "123 云盘会员青春版"

2. **安装脚本**
   - 点击脚本页面
   - 点击 "安装" 按钮

### 方法三：手动安装

1. **下载脚本文件**
   ```bash
   # 使用 curl 下载
   curl -O https://github.com/hmjz100/123panYouthMember/raw/main/123%20云盘会员青春版.user.js
   
   # 使用 wget 下载
   wget https://github.com/hmjz100/123panYouthMember/raw/main/123%20云盘会员青春版.user.js
   ```

2. **导入脚本**
   - 打开用户脚本管理器
   - 选择 "添加新脚本"
   - 复制脚本内容并粘贴
   - 保存脚本

## 基础配置

### 默认配置

脚本安装后使用以下默认配置：

```javascript
var user = {
    vip: 1,                    // 开启会员功能
    svip: 1,                   // 显示为超级会员
    pvip: 1,                   // 显示为长期会员
    ad: 1,                     // 关闭广告
    name: "百闻不如一见",      // 默认用户名
    photo: "https://cdn.auth0.com/avatars/bw.png", // 默认头像
    mail: "",                  // 使用原邮箱
    phone: "",                 // 使用原手机号
    id: "",                    // 使用原ID
    level: 128,                // 最高成长等级
    endtime: 253402185600,     // 永久有效
    debug: 0                   // 关闭调试
};
```

### 快速配置

#### 1. 修改用户名和头像

```javascript
var user = {
    vip: 1,
    svip: 1,
    pvip: 1,
    ad: 1,
    name: "我的自定义用户名",                    // 修改这里
    photo: "https://example.com/my-avatar.jpg", // 修改这里
    // 其他配置保持不变
    mail: "",
    phone: "",
    id: "",
    level: 128,
    endtime: 253402185600,
    debug: 0
};
```

#### 2. 调整会员等级

```javascript
var user = {
    vip: 1,
    svip: 1,       // 1=超级会员，0=普通会员
    pvip: 0,       // 1=长期会员，0=临时会员
    ad: 1,
    // 其他配置...
};
```

#### 3. 设置成长等级

```javascript
var user = {
    // 其他配置...
    level: 64,     // 1-128，数字越大等级越高
    // 其他配置...
};
```

## 高级配置

### 会员过期时间设置

```javascript
var user = {
    // 其他配置...
    endtime: 2147483648,  // 2038年1月19日
    // 其他配置...
};
```

#### 常用时间戳

```javascript
// 时间戳转换工具
function timestampToDate(timestamp) {
    return new Date(timestamp * 1000).toLocaleString();
}

// 常用时间戳
1638288000    // 2021-11-31 00:00:00 (123云盘上线)
1727539200    // 2024-09-28 00:00:00 (功能发布)
2147483648    // 2038-01-19 11:14:08 (2038年问题)
253402185600  // 9999-12-31 00:00:00 (永久有效)
```

### 调试模式配置

#### 开发调试

```javascript
var user = {
    // 其他配置...
    debug: 1,  // 显示所有调试信息
    name: "调试用户",
    level: 64
};
```

#### 问题排查

```javascript
var user = {
    // 其他配置...
    debug: 2,  // 显示基本调试信息
};
```

#### 网络调试

```javascript
var user = {
    // 其他配置...
    debug: 3,  // 仅显示请求头修改信息
};
```

### 安全配置

#### 保护敏感信息

```javascript
var user = {
    // 其他配置...
    mail: "",   // 保持空字符串，使用原邮箱
    phone: "",  // 保持空字符串，使用原手机号
    id: "",     // 保持空字符串，使用原ID
};
```

#### 自定义敏感信息（不推荐）

```javascript
var user = {
    // 其他配置...
    mail: "custom@example.com",  // 自定义邮箱（可能影响支付）
    phone: "13800138000",        // 自定义手机号（可能影响支付）
    id: "123456789",             // 自定义ID（可能影响支付）
};
```

## 功能使用

### 会员功能

#### 1. 基础会员功能

```javascript
var user = {
    vip: 1,     // 开启会员功能
    svip: 0,    // 普通VIP
    pvip: 0,    // 临时会员
};
```

**效果**：
- 显示 VIP 标识
- 享受基础会员功能
- 显示会员过期时间

#### 2. 超级会员功能

```javascript
var user = {
    vip: 1,
    svip: 1,    // 超级VIP
    pvip: 0,    // 临时会员
    ad: 1,      // 关闭广告
};
```

**效果**：
- 显示超级 VIP 标识
- 关闭广告显示
- 享受更多会员功能

#### 3. 长期会员功能

```javascript
var user = {
    vip: 1,
    svip: 1,
    pvip: 1,    // 长期会员
    ad: 1,
};
```

**效果**：
- 显示长期 VIP 标识
- 显示"永久有效"
- 享受所有会员功能

### 下载功能

#### 单文件下载

脚本自动处理单文件下载，无需额外配置：

1. 在 123 云盘中选择文件
2. 点击下载按钮
3. 脚本自动优化下载链接

#### 批量下载

```javascript
// 脚本会自动拦截批量下载限制
// 当遇到流量超限时，会显示友好提示：
// "请不要多选文件！服务器不允许免费使用打包下载，已为您拦截支付窗口"
```

### 用户界面

#### 头部横幅

脚本会自动修改页面头部，显示感谢信息：

- **文本**：感谢您使用会员青春版，喜欢的话就来给个 Star 吧~
- **按钮**：Github（链接到项目页面）

#### 用户信息显示

脚本会修改用户信息显示：

- 自定义用户名
- 自定义头像
- 会员等级标识
- 成长等级显示

## 常见问题

### Q1: 脚本安装后没有效果？

**A**: 请检查以下几点：

1. **确认脚本已启用**
   - 打开用户脚本管理器
   - 确认脚本状态为"已启用"

2. **确认网站匹配**
   - 脚本仅在 123 云盘相关域名下生效
   - 支持的域名：*.123pan.com, *.123pan.cn, *.123684.com, *.123865.com, *.123952.com, *.123912.com

3. **清除浏览器缓存**
   - 按 Ctrl+Shift+Delete (Windows) 或 Cmd+Shift+Delete (Mac)
   - 清除缓存和 Cookie

4. **检查控制台错误**
   - 按 F12 打开开发者工具
   - 查看 Console 标签页是否有错误信息

### Q2: 如何自定义用户名和头像？

**A**: 修改脚本中的配置：

```javascript
var user = {
    // 其他配置...
    name: "您的用户名",                    // 修改这里
    photo: "https://example.com/avatar.jpg", // 修改这里
    // 其他配置...
};
```

### Q3: 为什么修改邮箱/手机号后无法支付？

**A**: 这是脚本的安全保护机制：

```javascript
// 建议保持以下配置为空字符串
var user = {
    mail: "",   // 保持原邮箱
    phone: "",  // 保持原手机号
    id: "",     // 保持原ID
};
```

### Q4: 如何开启调试模式？

**A**: 修改 debug 配置：

```javascript
var user = {
    // 其他配置...
    debug: 1,  // 0=关闭，1=全部，2=基本，3=仅Header
};
```

### Q5: 脚本会影响账号安全吗？

**A**: 脚本设计时已考虑安全性：

- 不修改服务器数据
- 仅修改客户端显示
- 提供敏感信息保护机制
- 不收集用户数据

## 故障排除

### 问题诊断步骤

#### 1. 检查脚本状态

```javascript
// 在浏览器控制台中执行
console.log(window['123 云盘会员青春版:主代码']);
// 应该返回 true
```

#### 2. 检查配置

```javascript
// 在浏览器控制台中执行
console.log(user);
// 应该显示当前配置对象
```

#### 3. 检查网络请求

1. 打开开发者工具 (F12)
2. 切换到 Network 标签页
3. 刷新页面
4. 查看是否有被拦截的请求

#### 4. 查看调试信息

```javascript
var user = {
    // 其他配置...
    debug: 1,  // 开启调试
};
```

### 常见错误及解决方案

#### 错误：脚本重复执行

**现象**：控制台显示脚本执行多次

**解决方案**：
- 检查是否有多个脚本管理器
- 确保只安装了一个版本的脚本

#### 错误：XMLHttpRequest 拦截失败

**现象**：会员功能不生效

**解决方案**：
1. 检查浏览器兼容性
2. 更新用户脚本管理器
3. 重新安装脚本

#### 错误：下载功能异常

**现象**：下载链接无法使用

**解决方案**：
1. 检查网络连接
2. 清除浏览器缓存
3. 尝试使用其他浏览器

### 性能优化

#### 1. 关闭调试模式

```javascript
var user = {
    // 其他配置...
    debug: 0,  // 生产环境关闭调试
};
```

#### 2. 减少 DOM 操作

脚本已优化 DOM 操作，避免重复处理：

```javascript
// 脚本会自动检查元素是否已处理
if (element.data("replaced")) return;
element.data("replaced", true);
```

#### 3. 内存管理

脚本使用 WeakMap 避免内存泄漏：

```javascript
const manager = {
    observers: new WeakMap(),  // 自动垃圾回收
    tasks: new Map(),
    instanceCounter: 0
};
```

## 更新维护

### 检查更新

#### 方法一：通过 GitHub

1. 访问 [项目页面](https://github.com/hmjz100/123panYouthMember)
2. 查看是否有新版本发布
3. 下载最新版本脚本

#### 方法二：通过用户脚本管理器

1. 打开用户脚本管理器
2. 找到已安装的脚本
3. 点击"检查更新"

### 更新步骤

1. **备份当前配置**
   ```javascript
   // 记录当前配置
   var currentConfig = {
       name: "我的用户名",
       photo: "https://example.com/avatar.jpg",
       // 其他配置...
   };
   ```

2. **安装新版本**
   - 下载最新脚本文件
   - 替换现有脚本

3. **恢复配置**
   ```javascript
   // 将配置复制到新脚本中
   var user = currentConfig;
   ```

### 版本兼容性

| 脚本版本 | 最低浏览器版本 | 推荐用户脚本管理器版本 |
|----------|----------------|------------------------|
| v1.0.4.9 | Chrome 60+ | Tampermonkey 4.0+ |
| v1.0.4.9 | Firefox 55+ | Greasemonkey 4.0+ |
| v1.0.4.9 | Safari 12+ | Tampermonkey 4.0+ |

### 维护建议

1. **定期检查更新**
   - 每月检查一次新版本
   - 关注项目 GitHub 页面

2. **备份配置**
   - 保存自定义配置
   - 记录特殊设置

3. **测试新版本**
   - 在测试环境先试用
   - 确认功能正常后再正式使用

4. **反馈问题**
   - 通过 GitHub Issues 反馈问题
   - 提供详细的错误信息

## 技术支持

### 获取帮助

1. **GitHub Issues**
   - 访问：[项目 Issues 页面](https://github.com/hmjz100/123panYouthMember/issues)
   - 搜索相关问题
   - 创建新的 Issue

2. **ScriptCat 社区**
   - 访问：[ScriptCat 脚本页面](https://scriptcat.org/script-show-page/2385)
   - 查看用户评论
   - 参与讨论

3. **开发者联系方式**
   - GitHub：[@hmjz100](https://github.com/hmjz100)
   - 项目主页：[123panYouthMember](https://github.com/hmjz100/123panYouthMember)

### 贡献代码

欢迎贡献代码和改进建议：

1. Fork 项目
2. 创建功能分支
3. 提交更改
4. 创建 Pull Request

### 许可证

本项目采用 AGPL-3.0 许可证，详见 [LICENSE](LICENSE) 文件。

---

*本使用指南基于 123 云盘会员青春版 v1.0.4.9 编写，如有疑问请参考项目文档或联系开发者。*