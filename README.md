# 🏠 时饲自习室

> 用时间，喂养专注 · 养成陪伴

## 技术栈

- 前端：纯 HTML/CSS/JS（单文件 SPA）
- 3D 渲染：Three.js + OrbitControls
- 3D 模型：GLB 格式（11 种猫狗品种）
- 数据存储：localStorage + IndexedDB

## 部署

已配置 Git LFS 管理 GLB 模型文件。

### GitHub Pages 部署步骤

```bash
# 1. 在 GitHub 创建新仓库（例如 shisi-study-room）

# 2. 推送代码
git add .
git commit -m "🏠 时饲自习室 v1.0"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/shisi-study-room.git
git push -u origin main

# 3. 在 GitHub 仓库 Settings → Pages → Source: Deploy from a branch → main → Save
# 等待几分钟后访问 https://YOUR_USERNAME.github.io/shisi-study-room/
```

## 功能

- 📱 手机号验证码登录
- 🐱🐶 11 种猫狗品种（5猫 + 6狗）
- 3D 户外草地场景
- ⏱️ 番茄钟（专注/短休/长休）
- 🍖 喂食 + 💧 喝水 + 🎾 玩耍 + 🏠 家居
- 🛍️ 商城（猫狗专属商品）
- 📊 学习统计 + 每日签到 + 等级系统
- 🖱️ 鼠标拖拽控制宠物移动
- 🏠 自习室列表 + 待办清单
