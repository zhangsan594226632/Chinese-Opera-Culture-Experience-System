
# 资料获取  点击  [**《基于springboot+vue沉浸式戏曲文化体验系统》资料**](https://nwqbsc0rm1n.feishu.cn/docx/QnFZdiPRloKSzwxY7hdc6MLUnlb)
---

## 一、项目概述

### 1\.1 项目背景

中华戏曲作为国家级非物质文化遗产，拥有极高艺术价值，但当下戏曲传播形式传统、推广渠道有限，年轻群体接触戏曲途径较少。传统线下戏曲展示方式受时间、地域限制，戏曲剧目音频视频、戏曲科普知识、线下戏曲体验活动难以面向大众高效推广。
为推动戏曲文化数字化传播，搭建**沉浸式戏曲文化体验系统**，采用前后端分离架构，面向普通游客提供线上戏曲浏览、音频播放、戏曲知识学习、线下戏曲活动报名；后台提供完整内容管理能力，实现戏曲资源信息化运营，打造线上沉浸式戏曲文化展示平台。

### 1\.2 项目目标

1. **面向前台游客用户**：浏览戏曲剧目、在线播放戏曲音频、查看戏曲科普知识、浏览戏曲线下活动、报名参与戏曲活动、查看系统公告、对戏曲进行点赞收藏评论。

2. **面向后台管理员**：管理注册用户、后台账号、戏曲分类、戏曲剧目（戏曲倾听）、戏曲科普知识、线下活动信息、用户活动报名记录、首页轮播图、系统公告；审核用户活动报名信息，管理戏曲评论。

3. 基于 SpringBoot \+ Vue 前后端分离架构，页面采用国风水墨戏曲设计风格，打造沉浸式传统文化浏览体验。

### 1\.3 技术选型

#### 后端技术栈

- 核心框架：SpringBoot 2\.7\.x

- ORM 框架：MyBatis / MyBatis\-Plus

- 数据库：MySQL 8\.0

- 工具包：Lombok、Hutool

- 文件管理：本地文件上传（戏曲音频、图片、封面）

- 权限认证：Session / Token 登录鉴权

- 项目构建：Maven

#### 前端技术栈

- 基础框架：Vue2/Vue3 \+ Vue\-CLI

- UI 组件库：Element UI / Element Plus

- HTTP 请求：Axios

- 路由：Vue Router

- 富文本编辑器：wangEditor（戏曲知识、公告内容编辑）

- 音频播放：HTML5 Audio 实现戏曲倾听播放

- 轮播组件：Swiper 首页 Banner 轮播

#### 部署环境

SpringBoot 内置 Tomcat；支持 Windows / Linux 服务器部署；前端打包 dist 部署 Nginx。

### 1\.4 系统角色划分

1. **前台游客用户**
注册登录后访问网站前端；浏览戏曲剧目、播放戏曲音频、收藏点赞戏曲、发表评论、查看戏曲知识、浏览活动信息、报名戏曲线下活动、查看系统公告、个人中心管理收藏与报名记录。

2. **后台管理员**
登录管理后台，拥有全部权限：用户管理、管理员账号管理、戏曲分类管理、戏曲剧目管理、戏曲知识管理、活动信息管理、活动报名审核、轮播图管理、系统公告管理、评论管理。

## 二、功能需求分析

### 2\.1 前台游客端功能（国风前端页面）

顶部导航菜单：首页、戏曲剧目、戏曲倾听、戏曲知识、活动信息、系统公告、个人中心

1. **首页模块**

    - 顶部戏曲主题 Banner 轮播图

    - 戏曲倾听推荐区块：卡片展示戏曲封面、戏曲名称、艺术家信息

    - 活动信息展示区块：戏曲活动图片展示

2. **戏曲剧目模块**

    - 分页展示全部戏曲；支持**戏曲名称搜索**

    - 戏曲分类标签筛选（越剧、各类戏曲分类）

    - 点击戏曲进入详情页面

3. **戏曲倾听（戏曲详情页）**

    - 展示戏曲封面、戏曲名称、艺术家、戏曲介绍、上传时间、收藏数量

    - HTML5 音频播放器播放戏曲音频文件

    - 功能按钮：收藏戏曲、点赞、踩

    - 评论区：用户发布评论，查看所有评论内容

4. **戏曲知识模块**
展示戏曲科普文章，图文详情，学习戏曲文化相关知识

5. **活动信息模块**
展示线下戏曲体验活动详情，游客可在线提交活动报名表单

6. **系统公告模块**

    - 公告列表展示：标题、发布日期、简介

    - 支持标题搜索、分页浏览公告；查看公告完整详情

7. **个人中心模块**

    - 用户信息修改

    - 我的收藏：已收藏戏曲

    - 我的活动报名：查看报名记录、审核状态

### 2\.2 后台管理端功能（左侧菜单栏管理系统）

登录页面：账号密码登录后台系统
后台左侧菜单：

1. **首页**：后台欢迎主页

2. **用户管理**：管理前台注册游客账号，增删改查用户信息

3. **管理员管理**：维护后台登录管理员账号，新增、编辑、删除管理员

4. **戏曲剧目管理**

    - 戏曲分类：维护戏曲分类信息，用于前端筛选

    - 戏曲剧目（戏曲倾听）：CRUD 戏曲信息；录入戏曲封面、戏曲名称、艺术家、戏曲介绍、上传戏曲音频文件；查看戏曲评论；支持按戏曲名称搜索

5. **戏曲知识管理**

    - 新增戏曲知识：标题、封面图片、发布时间、富文本正文

    - 对戏曲科普文章进行新增、修改、删除、查看详情

6. **活动信息管理**
维护线下戏曲活动基础信息，发布、编辑、删除戏曲活动

    - **活动报名**：查看所有用户报名数据；按活动名称、审核状态筛选；对报名记录执行审核操作（通过 / 驳回）；查看报名详情

7. **系统管理**

    - 轮播图管理：维护前台首页 Banner 轮播图片

    - 系统公告管理：新增、修改、删除公告；支持标题搜索公告信息

## 三、数据库设计

### 3\.1 核心数据表结构

#### （1）user 游客用户表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键自增|
|username|varchar|登录账号（唯一）|
|password|varchar|登录密码|
|nickname|varchar|昵称|
|avatar|varchar|头像地址|
|phone|varchar|手机号|
|create\_time|datetime|注册时间|

#### （2）admin 后台管理员表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|username|varchar|管理员账号|
|password|varchar|密码|
|name|varchar|管理员姓名|

#### （3）opera\_category 戏曲分类表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|category\_name|varchar|分类名称（越剧、京剧等）|
|sort|int|排序|

#### （4）opera 戏曲剧目表（戏曲倾听）

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|category\_id|bigint|戏曲分类 ID|
|opera\_name|varchar|戏曲名称|
|artist|varchar|艺术家|
|cover\_img|varchar|戏曲封面图片地址|
|opera\_intro|text|戏曲介绍|
|audio\_url|varchar|戏曲音频文件地址|
|like\_num|int|点赞数量|
|collect\_num|int|收藏数量|
|create\_time|datetime|上传时间|

#### （5）opera\_comment 戏曲评论表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|opera\_id|bigint|戏曲 ID|
|user\_id|bigint|评论用户 ID|
|content|text|评论内容|
|create\_time|datetime|评论时间|

#### （6）opera\_collect 用户戏曲收藏表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|user\_id|bigint|用户 ID|
|opera\_id|bigint|戏曲 ID|
|create\_time|datetime|收藏时间|

#### （7）opera\_knowledge 戏曲知识表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|title|varchar|知识标题|
|cover\_img|varchar|封面图片|
|publish\_time|datetime|发布时间|
|content|text|富文本正文内容|

#### （8）activity 活动信息表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|activity\_name|varchar|活动名称|
|activity\_place|varchar|活动地点|
|activity\_img|varchar|活动配图|
|activity\_content|text|活动详情介绍|
|start\_time|datetime|活动开始时间|
|end\_time|datetime|活动结束时间|

#### （9）activity\_sign 活动报名表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|sign\_no|varchar|报名编号|
|activity\_id|bigint|活动 ID|
|user\_id|bigint|报名用户 ID|
|user\_name|varchar|联系人姓名|
|phone|varchar|联系方式|
|sign\_count|int|报名人数|
|sign\_time|datetime|报名提交时间|
|audit\_status|varchar|审核状态：待审核 / 通过 / 驳回|
|audit\_reply|varchar|审核回复内容|

#### （10）notice 系统公告表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|title|varchar|公告标题|
|img\_url|varchar|公告图片|
|content|text|公告正文|
|publish\_date|date|发布日期|
|create\_time|datetime|创建时间|

#### （11）swiper 轮播图表

|字段名|类型|说明|
|---|---|---|
|id|bigint|主键|
|img\_url|varchar|轮播图片地址|
|link\_url|varchar|跳转链接|
|sort|int|排序序号|

## 四、系统模块流程设计

### 4\.1 前台用户访问流程

1. 用户访问首页，自动加载轮播图、戏曲推荐、活动展示

2. 浏览戏曲剧目 → 通过分类 / 名称检索 → 进入戏曲详情页

3. 戏曲详情：播放音频、点赞、收藏、发布评论

4. 用户查看戏曲科普知识、浏览线下戏曲活动

5. 用户选择活动，填写信息提交活动报名，后台管理员审核

6. 用户进入个人中心，查看收藏戏曲、报名记录与审核状态

7. 浏览系统公告，了解平台最新通知

### 4\.2 后台管理员操作流程

1. 管理员账号登录后台管理系统

2. 基础数据维护：上传首页轮播图、发布系统公告

3. 戏曲资源维护：新增戏曲分类、录入戏曲剧目信息，上传封面与音频；新增戏曲科普知识文章

4. 活动运营：添加线下戏曲活动，查看用户报名记录，执行报名审核

5. 用户管理：管理前台游客账号，管理后台操作员账号

6. 内容审核：查看戏曲评论，管理违规评论

## 五、页面原型说明
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/15ce7a4994d64a15844d0fe6cb72ce4f.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d650c2728c5a452cbf68fac2659cc764.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f072f66d20664ccdaf8041ffb81d7cc4.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ff5a4c2c2d2443e3bb926eaa54f885a0.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3d6750b67bfc433ba1e1450308cd5f34.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/64746637f85c46ecb036f95bdbf5704f.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e12bbe309f0147529bfd9b4f9598fa0c.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/876a9d69b79441918c218eea0ee801eb.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e3d40697265f4dc5bdda7f4de7eb8c34.png#pic_center)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e708ec37021e415b9e04f140ef3b1164.png#pic_center)


### 5\.1 前台页面（国风水墨戏曲风格）

1. **前台首页**
顶部导航栏，戏曲主题 Banner 轮播；下方戏曲倾听推荐卡片区块、活动信息展示区块。

2. **戏曲剧目列表页**
戏曲名称搜索框；戏曲分类标签筛选；戏曲卡片列表。

3. **戏曲倾听详情页**
戏曲封面图、戏曲信息表单展示；HTML5 音频播放器；收藏、点赞按钮；评论输入框与评论列表。

4. **戏曲知识页面**
展示戏曲科普图文内容；新增弹窗使用富文本编辑器编辑正文。

5. **活动信息页面**
展示戏曲线下活动图文，支持用户在线报名。

6. **系统公告列表页**
公告卡片列表，标题搜索、分页浏览，点击查看公告详情。

### 5\.2 后台管理页面

1. **后台登录页**
账号、密码输入框，登录按钮，进入管理系统。

2. **后台主布局**
左侧垂直功能菜单栏，顶部标签页，右侧表格操作区域；标准后台 CRUD 布局（新增、修改、删除、详情、搜索、分页）。

3. **戏曲倾听管理页面**
表格展示戏曲列表：封面、戏曲名称、戏曲文件、艺术家、上传时间、点赞、收藏数量；操作：详情、查看评论。

4. **新增戏曲知识弹窗**
输入标题、上传封面、选择发布时间、富文本编辑器录入正文。

5. **活动报名管理页面**
表格展示报名编号、活动名称、联系人、电话、报名人数、审核状态；支持筛选、审核操作、查看详情。

6. **系统公告管理页面**
公告标题搜索；表格展示公告标题、图片；支持新增、修改、删除公告。

## 六、核心接口设计

### 6\.1 用户模块接口

```Plain Text
POST /api/user/register      游客注册
POST /api/user/login         前台用户登录
GET  /api/user/info          获取登录用户信息
PUT  /api/user/update        修改个人信息
```

### 6\.2 戏曲剧目接口

```Plain Text
GET  /api/opera/category/list   获取戏曲分类
GET  /api/opera/list            前台戏曲分页列表（名称搜索、分类筛选）
GET  /api/opera/{id}            获取戏曲详情
POST /api/opera/like            戏曲点赞
POST /api/opera/collect         戏曲收藏/取消收藏
POST /api/opera/comment/save    新增戏曲评论
GET  /api/opera/{id}/comment    获取戏曲评论列表
```

### 6\.3 戏曲知识接口

```Plain Text
GET  /api/knowledge/list        前台戏曲知识列表
GET  /api/knowledge/{id}        知识详情
POST /admin/knowledge/save      后台新增戏曲知识
PUT  /admin/knowledge/update    修改戏曲知识
```

### 6\.4 活动与报名接口

```Plain Text
GET  /api/activity/list         获取活动列表
GET  /api/activity/{id}        活动详情
POST /api/activity/sign/save    用户提交活动报名
GET  /admin/sign/list          后台查询报名记录
PUT  /admin/sign/audit         审核报名记录
```

### 6\.5 公告、轮播图接口

```Plain Text
GET  /api/notice/list           前台公告分页+标题搜索
GET  /api/notice/{id}          公告详情
GET  /api/swiper/list           获取首页轮播图
POST /admin/notice/save        后台新增公告
```

## 七、系统部署方案

1. **数据库部署**
安装 MySQL8\.0，执行项目 SQL 脚本，初始化数据表与测试账号。

2. **后端部署**
SpringBoot 项目打包 Jar 包，`java -jar xxx.jar`运行；yml 配置数据库连接、文件上传存储路径。

3. **前端部署**
Vue 项目执行`npm run build`打包 dist 静态资源，部署至 Nginx；配置反向代理转发后端接口，解决跨域。

4. **文件存储**
戏曲音频、图片、封面采用本地存储，可扩展为阿里云 OSS 对象存储。

## 八、系统测试要点

1. **功能测试**

    - 用户注册、登录、退出功能正常

    - 戏曲列表检索、分类筛选正常；音频播放器正常播放戏曲文件

    - 戏曲点赞、收藏、评论功能正常

    - 用户活动报名提交；后台可以审核报名状态

    - 后台所有模块新增、修改、删除、搜索、分页功能正常

2. **权限测试**

    - 未登录用户无法执行收藏、评论、活动报名操作

    - 前台游客无法访问后台管理地址

3. **兼容性测试**
前台页面适配 Chrome、Edge 主流浏览器；后台管理系统适配 PC 端。

## 九、系统扩展方向

1. 增加戏曲视频播放功能，支持视频资源上传播放

2. 集成在线聊天室，戏曲爱好者互动交流

3. 添加戏曲票务在线购买功能

4. 接入微信小程序，移动端便捷访问戏曲资源

5. 后台增加数据统计看板：戏曲播放量、收藏排行、活动报名统计

6. 增加戏曲角色、服饰、乐器知识库拓展

## 十、项目总结

沉浸式戏曲文化体验系统基于 SpringBoot\+Vue 前后端分离架构，分为**国风前端展示平台**与**后台内容管理平台**。系统以戏曲文化传播为核心，整合戏曲剧目音频播放、戏曲知识科普、线下戏曲活动报名、平台公告等功能，搭建面向大众的线上戏曲文化体验平台。
系统区分普通游客与后台管理员角色，实现戏曲数字化展示、内容统一管理，打破传统戏曲传播地域限制，助力传统戏曲文化线上推广与传承，具备良好实用价值与文化传播意义。






