# 二维码更新指南

## 文件位置

- 二维码图片: `ui/public/wechat-qr.jpg`
- 展示页面: `ui/public/wechat.html`

## 更新步骤

### 方法1: 替换图片文件

1. 获取新的微信群二维码图片
2. 将图片重命名为 `wechat-qr.jpg`
3. 替换 `ui/public/wechat-qr.jpg`
4. 部署后刷新页面即可

### 方法2: 修改图片链接

如果使用图床:
1. 上传二维码到图床获取链接
2. 编辑 `ui/public/wechat.html`
3. 找到第 35 行:
   ```html
   <img src="/wechat-qr.jpg" alt="微信群二维码">
   ```
4. 将 `/wechat-qr.jpg` 替换为你的图床链接

## 注意事项

- 微信群二维码 7 天后会自动过期，请及时更新
- 建议使用企业微信或第三方活码生成永久链接
- 图片格式支持: jpg, png
