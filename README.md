# 导航站 · iApp 原生版

基于 iApp V2.99978 的源码工程，页面使用原生 `TextView`、`EditText`、
`CardView`、`ScrollView` 与 `ListView`，不使用 HTML/WebView 绘制界面。

首页搜索、分类筛选、站点详情和外部打开、收藏/点赞、本地账号、站点/动态发布、
个人内容列表及本地反馈均为原生页面交互。站点、动态与账号数据保存在本机；
此版本不包含原 HTML 原型中的云端同步、图片上传和主题切换功能。

将 `NavStation.iApp` 导入 iApp 工程列表后，从 `src/main.iyu` 运行。
`NavStation.iApp` 为便于导入的打包文件，`src/` 与 `res/` 是对应源码和数据。
