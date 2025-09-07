## 参考手册（公开行为与可用函数）

本页面描述脚本对浏览器 API 的 Hook 行为、关键拦截点以及可复用的辅助函数签名。

### 运行环境与守护
- 运行时机：`document-start`
- 单次执行保护：通过 `window[encodeURIComponent('123 云盘会员青春版:主代码')]` 防止重复执行
- 依赖：`jQuery 3.6.0`（由 `@require` 自动注入）

### 配置对象（“公共配置 API”）
- 对象名：`user`（脚本顶部定义）
- 职责：控制会员展示、广告移除、下载直链处理、调试输出等行为
- 详见：`configuration.md`

### Hook 行为一览
- `unsafeWindow.XMLHttpRequest.prototype.open(method, url, ...)`
  - 用户信息类：
    - `api/user/info`
      - 强制 `Vip=true`，并根据 `svip/pvip/endtime` 组合设置 `VipLevel`、`UserVipDetail`、`VipExpire`、`UserVipDetailInfos` 等字段
      - `pvip=1` 时展示“永久有效”并附加 `UserPermanentVIPDetailInfos`
    - `user/report/info`
      - 设置 `vipType`/`vipSub`/`developSub` 为 1/2/3（由 `pvip/svip` 决定）
  - 下载直链类：
    - `file/download_info`、`share/download/info`
      - 解析/统一 `DownloadUrl|DownloadURL`，加上 `auto_redirect=0`
      - 如非 `web-pro` 源，重写为 `https://web-pro2.123952.com/download-v2/?params=...&is_s3=0`
    - `file/batch_download_info`、`file/batch_download_share_info`
      - 同单文件逻辑统一直链；超过流量或受限（`code=5113/5114` 等）时，返回指引错误，避免触发支付
  - 付费与敏感操作拦截：
    - `order/prepayment`、`user/get_vcode`、`user/modify_passport`、`get/mail_code`、`option/mail`
      - 当 `mail/phone/id` 任意被修改时，返回错误并终止后续流程，防止风险
  - 埋点/统计拦截：
    - URL 包含 `web_logs` 或 `metrics` 直接抛错中断

- `unsafeWindow.XMLHttpRequest.prototype.setRequestHeader(name, value)`
  - 在 `url` 包含 `download` 且 `name === 'platform'` 时，随机替换为 `android`/`ios`

- `unsafeWindow.fetch(url, options)`
  - URL 包含 `web_logs` 或 `metrics` 直接抛错中断

- `unsafeWindow.atob(input)`
  - 优先对 `input` 做 `decodeURIComponent` 后再解码，增强对 URL 安全 Base64 的兼容

### 界面增强
- 使用 `waitForKeyElements` 在页面头部注入引导与 Github 跳转按钮：
  - 目标选择器：`.frontend-layout-header > .frontend-layout-header-left > .frontend-layout-header-left-cdn`
  - 行为：替换文案为“感谢您使用会员青春版...”，并将按钮指向仓库地址

### 辅助函数：waitForKeyElements
函数签名：
```js
waitForKeyElements(
  selectorElem,          // string | jQuery 选择器
  actionFunction,        // (jEl: JQuery) => void | truthy 结束标志
  bWaitOnce?,            // boolean：处理一次后停表
  iframeSelector?,       // string：在指定 iframe 内查找
  controlKey?            // string：同一控制键可取消并重建观察
)
```

核心特性：
- 使用 `MutationObserver` 监听 DOM 变化，自动对新出现的匹配元素执行 `actionFunction`
- 内置任务管理：避免重复处理同一元素；可通过 `controlKey` 控制任务替换

示例：在任一页面右上角注入一个按钮（示例代码需在脚本内使用或二次开发）：
```js
waitForKeyElements('#app .toolbar', (el) => {
  if (el.find('.my-btn').length) return;
  const btn = $('<button class="my-btn">一键跳转</button>');
  btn.on('click', () => window.open('https://github.com/hmjz100/123panYouthMember', '_blank'));
  el.append(btn);
});
```

### 稳定性与兼容性
- 以上拦截点以当前站点接口命名为准，若后续站点变更接口路径或结构，可能需要更新脚本。
- 建议将 `debug` 设置为 `2` 排查问题，并在 Issue 区提供控制台日志与网络请求截图。