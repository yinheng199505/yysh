<p align="center">
    <img src="https://gitee.com/opensolon/ruoyi-solon/raw/master/ruoyi-solon-ui/src/assets/images/logo/logo.png" alt="" />
</p>

<h1 align="center">RuoYi-Solon</h1>
<h3 align="center">v2026.01</h3>

<h4 align="center">基于 Solon 和 Vue 前后端分离的Java快速开发框架</h4>

<p align="center">
    <a href="https://gitee.com/opensolon/ruoyi-solon/stargazers">
        <img src="https://gitee.com/opensolon/ruoyi-solon/badge/star.svg?theme=dark" alt="" />
    </a>
	<a href="https://gitee.com/opensolon/ruoyi-solon/blob/master/LICENSE">
	    <img src="https://img.shields.io/badge/License-Apache 2.0-green" alt="" />
	</a>
</p>

## 平台简介
若依是一套开源的快速开发平台。

* 采用前后端分离的模式，单体架构。
* 后端技术栈：Solon、HikariCP、Mybatis-Flex、Redisson、Sa-Token、Hutool等。
* 前端技术栈：Vue、Vue-Router、Vuex/Pinia、Element-UI/Element-Plus、Axios等。
* 微服务版请移步 [RuoYi-Cloud-Solon](https://gitee.com/opensolon/ruoyi-cloud-solon)。
* 移动端版请移步 [RuoYi-App](https://gitee.com/lcm742320521/ruoyi-app)。

## 框架对比
与基于`SpringBoot`开发的版本对比：

|    |  Solon版  |  SpringBoot版  |
|  :--:  |  :--:  |  :--:  |
|  打包体积（MB）  |  46.64  |  72.15  |
|  启动速度（s）  |  1.4  |  4.6  |
|  内存占用（%）  |  4.1  |  8.1  |

## 版本分支
* 默认`master`分支，后端采用`Maven`作为构建工具。
* `gradle`分支，后端采用`Gradle`作为构建工具。
> 不建议直接`clone`分支代码，推荐下载`发行版`或`标签`中的最新版本。

## 系统模块
~~~
com.ruoyi
├── ruoyi-admin                        // 接口模块 [8080]
├── ruoyi-common                       // 通用模块
├── ruoyi-framework                    // 框架核心
├── ruoyi-gen                          // 代码生成
├── ruoyi-schedule                     // 任务调度
├── ruoyi-solon-ui                     // 前端框架 [80]（Vue3）
├── ruoyi-solon-ui-vue2                // 前端框架 [80]（Vue2）
├── ruoyi-system                       // 系统模块
├── pom.xml                            // 公共依赖
~~~

## 内置功能
1.  用户管理：用户是系统操作者，该功能主要完成系统用户配置。
2.  部门管理：配置系统组织机构（公司、部门、小组），树结构展现支持数据权限。
3.  岗位管理：配置系统用户所属担任职务。
4.  菜单管理：配置系统菜单，操作权限，按钮权限标识等。
5.  角色管理：角色菜单权限分配、设置角色按机构进行数据范围权限划分。
6.  字典管理：对系统中经常使用的一些较为固定的数据进行维护。
7.  参数管理：对系统动态配置常用参数。
8.  通知公告：系统通知公告信息发布维护。
9.  操作日志：系统正常操作日志记录和查询；系统异常信息日志记录和查询。
10. 登录日志：系统登录日志记录查询包含登录异常。
11. 在线构建：拖动表单元素生成相应的HTML代码。
12. 代码生成：前后端代码的生成（java、html、xml、sql）支持CRUD下载。
13. 定时任务：任务调度及调度日志记录。
14. 服务监控：监视当前系统CPU、内存、磁盘、堆栈等相关信息。
15. 系统接口：根据业务代码自动生成相关的api接口文档。
16. 在线用户：当前系统中活跃用户状态监控。
17. 缓存监控：对系统的缓存信息查询。
18. SQL审计：慢sql记录。

## 版本要求
|    |  要求  |  推荐  |
|  :--:  |  :--:  |  :--:  |
|  JDK  |  >= 1.8  |  1.8  |
|  Maven  |  >= 3.6.3  |  3.6.3  |
|  NodeJS |  >= 18  |  18.20.8  |
|  MySQL |  >= 5.6  |  5.6.36  |
|  Redis |  >= 3  |  3.2.100  |

## 捐赠支持
<img src="https://gitee.com/opensolon/ruoyi-solon/raw/master/ruoyi-solon-ui/src/assets/images/pay.png" alt="" />

## 群
<img src="https://gitee.com/opensolon/ruoyi-solon/raw/master/qun.png" alt="" />
"# yysh" 
