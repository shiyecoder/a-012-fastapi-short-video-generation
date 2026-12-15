# 基于FastAPI+Vue的短视频生成平台的设计与实现

**项目编号** `A-012`  
**技术栈** Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-012，基于FastAPI+Vue的短视频生成平台的设计与实现」。具体材料以回复为准。

## 项目简介

基于阿里云百炼平台，使用 AI 生成"视频+音频"形式的 15-30 秒短视频。视频可选择风格（风景、汽车、城市、动漫等），音频以"今天是 X 月 X 日"开头，后续播报当日天气或运势。

为管理员提供线路、管理员、上传、公共等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　主题与脚本生成、多风格模板、TTS 语音合成、生成任务状态跟踪、作品库与在线播放、审核与上下架。

#### 核心功能

**用户端功能（参考 LibTV 样式）**

- 视频分类筛选（全部、风景、汽车、城市、动漫、教育、工具）。
- 视频网格展示，含作者、标题、封面。
- **创作页**　选择风格、输入主题（默认日期+天气/运势），调用百炼生成。
- 个人中心（修改信息、修改密码、上传头像）。

**后台管理功能**

今日数据卡片（用户/视频/任务/在线）。用户管理（增删改查、启用禁用、分页）。任务管理（生成任务列表、状态、重试）。菜单管理（CRUD，前端隐藏入口）。个人信息（含头像上传同步右上角）。

精美登录注册页 + 主题背景图。

**通用规范**

- 图片字段全部使用上传组件（不允许填 URL）。
- 时间统一通过全局 formatDate 函数处理。
- 搜索下拉框统一宽度（180px 左右）。
- 菜单根据角色权限动态加载。
- 隐藏"菜单管理"和"分配菜单中的菜单管理选项"。
- **配色**　以深色 + 蓝/青为主，禁用紫色和橙色。

- **状态驱动**　4 个字段使用枚举值表达业务状态（如 user.gender、user.status、menu.type），状态流转在服务层集中处理，前端只做展示。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 user、role、menu）建立索引，10 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（SQLAlchemy Pool），避免每次请求新建连接。

#### 系统设计

- **AI 服务**　阿里云百炼（DashScope）—— 文本生成、视频生成（wanx）、TTS 语音合成。

请求自上而下穿过各层，返回值再自下而上封装。登录态校验通过装饰器注入到每个接口函数上。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-012/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-012」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
