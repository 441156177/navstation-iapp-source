导航站 · iApp 原生源码

工程格式：iApp V2.99978 源码工程
包名：com.navstation.discover
页面：main.iyu 首页、category.iyu 分类、sites.iyu 站点列表、
site_detail.iyu 站点详情、publish.iyu 提交站点、feed_live.iyu 动态、
post.iyu 发布动态、mine.iyu 个人中心、auth_live.iyu 本地登录注册、
settings.iyu 设置、feedback.iyu 本地意见反馈。

res/sites.json、res/feeds.json、res/categories.json 内置原网页的 54 个站点、
15 条动态及 8 个分类。站点搜索、详情、收藏、点赞、发布、账号和反馈数据
在本机保存；应用不包含云端同步服务，跨设备同步需另行开发并部署后端。

导入：将 NavStation.iApp 导入 iApp 工程列表，打开工程后从 src/main.iyu 运行。
页面使用 iApp 原生控件与 ListView。源码尚未在 iApp IDE 或设备运行验证。
