# 记账本

个人记账 PWA 应用，纯前端实现，数据存储在浏览器本地。

## 功能

- 收入/支出记录管理（增删改查）
- 月度预算设置与超支提醒
- 支出分类饼图 + 近6月收支趋势柱状图
- PWA 可安装到手机/电脑桌面
- 离线可用
- 数据导出/导入备份

## 部署到 GitHub Pages

### 1. 创建 GitHub 仓库
在 [GitHub](https://github.com/new) 新建一个仓库，例如 `bookkeeping`。

### 2. 推送代码
```bash
cd bookkeeping
git init
git add .
git commit -m "初始版本"
git remote add origin https://github.com/你的用户名/bookkeeping.git
git branch -M main
git push -u origin main
```

### 3. 开启 GitHub Pages
- 进入仓库 → Settings → Pages
- Source 选择 `Deploy from a branch`
- Branch 选择 `main`，目录选择 `/ (root)`
- 点击 Save

### 4. 访问
几分钟后，访问 `https://你的用户名.github.io/bookkeeping/` 即可使用。

### 5. 安装到手机
- iPhone: Safari 打开链接 → 点击分享按钮 →「添加到主屏幕」
- Android: Chrome 打开链接 → 菜单 →「添加到主屏幕」
