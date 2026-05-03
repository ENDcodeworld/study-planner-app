# 考研助手 App

> 何峥源考研备考助手 - 手机App版本

## 📱 功能

- 📊 **仪表盘** - 考研倒计时、统计概览、今日课程/任务
- 📅 **课程表** - 本科课程管理、周视图
- 📖 **科目管理** - 考研科目分类、目标分、进度追踪
- ✅ **任务清单** - 每日任务、优先级、状态管理
- ⏱️ **学习记录** - 时长统计、效率评分
- 🧠 **知识点库** - AI智能总结、艾宾浩斯复习
- 🔬 **学术研究** - 3条研究线进度
- 📆 **校历** - 倒计时、重要时间节点

## 🛠️ 开发环境

### 方式一：HBuilderX（推荐）

1. 下载 [HBuilderX](https://www.dcloud.io/hbuilderx.html)
2. 导入本项目
3. 运行 → 运行到浏览器 / 运行到手机模拟器
4. 发行 → 原生App-云打包 / 原生App-本地打包

### 方式二：命令行

```bash
# 安装依赖
npm install

# 开发模式
npm run dev

# 打包App
npm run build
```

## 📦 打包APK

### HBuilderX云打包（推荐）

1. 打开 HBuilderX
2. 打开本项目
3. 发行 → 原生App-云打包
4. 选择 Android
5. 使用公共测试证书 或 上传自有证书
6. 等待打包完成下载APK

### 本地打包

需要 Android Studio 和 Android SDK：
1. `npm run build` 构建前端资源
2. 使用 Android Studio 打开 `android` 目录
3. Build → Generate Signed Bundle / APK

## ⚙️ 配置后端API

App默认连接 `http://localhost:5001/api`

修改为你的服务器地址：

```javascript
// 在各页面中修改 API_BASE
const API_BASE = 'http://你的服务器IP:5001/api';
```

## 📁 项目结构

```
study-planner-app/
├── pages/               # 页面
│   ├── index/          # 仪表盘首页
│   ├── courses/        # 课程表
│   ├── subjects/       # 科目管理
│   ├── tasks/         # 任务清单
│   ├── study/         # 学习记录
│   ├── knowledge/     # 知识点库
│   ├── research/      # 学术研究
│   └── schedule/      # 校历
├── static/             # 静态资源
├── App.vue            # 应用入口
├── main.js            # 主入口
├── pages.json         # 路由配置
├── manifest.json      # App配置
└── package.json       # 依赖
```

## 👤 作者

**何峥源**
- 东莞城市学院 2025级 网络与新媒体
- GitHub: [@ENDcodeworld](https://github.com/ENDcodeworld)

## 📄 License

MIT
