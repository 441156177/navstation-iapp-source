导航站 · iApp 原生版

工程格式：iApp V2.99978 源码工程
包名：com.navstation.discover
入口：首页 src/main.iyu

界面由 iApp 原生 TextView、EditText、CardView、ScrollView 和 ListView 组成，
不使用 HTML/WebView 绘制界面。

交互：站点搜索（包含名称、简介、标签和分类）、8 个分类筛选、站点详情和外部
打开、收藏与点赞、本地账号注册/登录、站点和动态发布、个人收藏/发布列表、
本地意见反馈。

数据：res/sites.json、res/feeds.json、res/categories.json 包含原型内置数据。
用户账号及新增站点、动态、反馈保存在本机。云端同步、图片头像上传和主题切换
未包含在本工程中；请勿将本地账号密码视为经过加密的云端凭据。

导入：将 NavStation.iApp 导入 iApp 工程列表，打开工程后从 src/main.iyu 运行。
源码需在 iApp IDE 或设备上导入验证。
