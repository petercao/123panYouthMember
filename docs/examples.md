## 使用示例与最佳实践

以下示例展示常见需求的推荐配置与效果。

### 1. 永久 SVIP 展示 + 去广告 + 超 1GB 下载
目标：页面展示为 SVIP 且长期会员，隐藏广告，优化下载直链。

```js
var user = {
  vip: 1,
  svip: 1,
  pvip: 1,
  ad: 1,
  endtime: 253402185600,
};
```

效果：
- 会员展示为 SVIP 且“永久有效”
- 页面广告隐藏
- 单文件/批量下载使用统一直链，避免自动跳转

### 2. 仅更改昵称头像，不动敏感信息
目标：只更换展示信息，避免账户风险。

```js
var user = {
  vip: 1,
  svip: 1,
  ad: 1,
  name: "小新的野餐",
  photo: "https://example.com/avatar.png",
  // 不设置 mail/phone/id
};
```

效果：
- 昵称与头像替换
- 支付/验证码相关能力不受影响（因未修改敏感字段）

### 3. 临时关闭脚本
目标：短时间内不希望脚本生效。

```js
var user = {
  vip: 0
};
```

或在脚本管理器中停用本脚本。

### 4. 调试问题
目标：定位因站点变化导致的失效。

```js
var user = {
  vip: 1,
  svip: 1,
  debug: 2
};
```

做法：
- 打开浏览器控制台，观察“Hook XHR”、“请求地址”、“修改回复”等日志
- 反馈问题时附上网络请求与控制台输出

### 5. 在自定义区域注入按钮（二次开发示例）
目标：在某个区域追加跳转按钮。

```js
waitForKeyElements('#app .toolbar', (el) => {
  if (el.find('.my-btn').length) return;
  const btn = $('<button class="my-btn">前往仓库</button>');
  btn.on('click', () => window.open('https://github.com/hmjz100/123panYouthMember', '_blank'));
  el.append(btn);
});
```

提示：该示例依赖脚本内提供的 `waitForKeyElements`，适用于二次开发。