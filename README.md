# 基于SpringBoot+微信小程序的校园快递代取

**项目编号** `A-233`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-233，基于SpringBoot+微信小程序的校园快递代取」。具体材料以回复为准。

## 项目简介

本系统旨在解决高校校园快递"最后一百米"的配送痛点，通过微信小程序+Web管理后台的方式，连接用户、代取员和管理员三方角色，实现快递代取任务发布、抢单接单、配送跟踪、评价投诉等全流程管理。

**功能范围覆盖**　代取任务发布、悬赏金额设定、代取员接单、按评分指定代取员、模拟支付与记录、订单状态跟踪。

#### 适用角色

- **普通用户**　发布代取任务的师生。
- **代取员**　接单并完成快递代取配送的学生。
- **管理员**　系统管理人员，负责审核、监管、数据统计等。

#### 核心功能

个人信息修改（头像、姓名、手机号、院系等）。

**快递代取任务管理**

发布代取任务（快递站点、取件码、收件人、送达地点、送达时间、备注、悬赏金额）。查看我的订单列表（待接单/进行中/已完成/已取消）。取消订单（仅待接单状态可取消）。指定代取员（根据评分选择代取员）。

对代取员进行评价（评分+文字评价）。

领取回收奖励（优惠券/现金红包模拟）。

代取员注册（手机号、密码、姓名、学号、院系、身份证号）。

**接单管理**

查看可接订单列表（附距离、价格信息）。取消已接订单（取消后20分钟内不可再接单）。自动接单设置（最多同时接5单）。

上传送达照片（图片上传组件）。

个人信息修改（含头像上传，头像同步显示在右上角）。

订单列表（按时间搜索、状态筛选、分页）。

根据快递站点距离设置价格区间。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　关联订单ID / 投诉人ID / 被投诉人ID / 投诉内容 / 投诉图片(多张逗号分隔) / 状态: 0-待处理 1-已处理 2-已驳回 / 处理回复 / 创建时间。
- **展示列**　通知标题 / 通知内容 / 目标类型: 0-全部 1-用户 2-代取员 / 发送者ID / 状态: 0-禁用 1-正常 / 创建时间 / 更新时间。

- **展示列**　订单ID / 评价用户ID / 被评价代取员ID / 评分(1-5) / 评价内容 / 创建时间。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/01.jpg)
[![用户管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/02.jpg)

[![列表页](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/03.jpg)
[![系统界面5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/04.jpg)

[![订单管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/05.jpg)
[![演示视频 01:00](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-233/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-233」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
