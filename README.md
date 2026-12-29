# 校园门户与信息发布平台

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/46874) · [GitHub](https://github.com/ouyangxiaobai/campus-portal-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/campus-portal-ssm)

学校可以集中维护新闻、公告和首页轮播图。NewsController 与 NoticeController 分别管理资讯和公告，普通用户在门户查看列表和详情。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 门户首页

![门户首页](docs/1.jpg)

### 资讯列表

![资讯列表](docs/2.jpg)

### 用户登录

![用户登录](docs/3.jpg)

### 轮播图管理

![轮播图管理](docs/4.jpg)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 15 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE ssm_xymh_sys CHARACTER SET utf8mb4;
USE ssm_xymh_sys;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8，将 src 设为源码及资源目录，WebContent 设为 Web 根目录。按依赖清单补齐类库后部署到 Tomcat 8.5。 将 config 也加入类路径，修改 [jdbc.properties](config/jdbc.properties) 的连接参数。入口为 index.jsp。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/ssm_xymh_sys`，访问 `http://localhost:8080/ssm_xymh_sys/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

录入一条测试新闻和一条公告，更新轮播图片，回到门户核对首页栏目与详情。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
QRCode.jar
ant.jar
aopalliance-1.0.jar
asm-3.3.jar
aspectjweaver-1.6.0.jar
async-http-client-1.8.13.jar
axiom-api-1.2.12.jar
axiom-impl-1.2.12.jar
axis2-adb-1.5.6.jar
axis2-kernel-1.5.6.jar
axis2-transport-http-1.5.6.jar
axis2-transport-local-1.5.6.jar
c3p0-0.9.1.1.jar
com.sun.net.ssl.jar
commons-beanutils-1.9.2.jar
commons-codec-1.9.jar
commons-collections-3.1.jar
commons-fileupload-1.3.1.jar
commons-io-2.5.jar
commons-lang3-3.3.2.jar
commons-logging-1.2.jar
commons-logging-api-1.1.jar
commons-net-3.3.jar
core-2.0.jar
dom4j-1.6.1.jar
dom4j-2.0.0-RC1.jar
druid-1.1.6.jar
dsn.jar
ehcache-1.6.2.jar
ezmorph-1.0.4.jar
fastjson-1.2.1.jar
fluent-hc-4.5.2.jar
gson-2.2.4.jar
httpasyncclient-4.0-beta3.jar
httpasyncclient-4.1.2.jar
httpasyncclient-cache-4.1.2.jar
httpclient-4.5.2.jar
httpclient-cache-4.5.2.jar
httpclient-win-4.5.2.jar
httpcore-4.4.5.jar
httpcore-nio-4.4.5.jar
httpmime-4.5.2.jar
imap.jar
jackson-annotations-2.8.6.jar
jackson-core-2.8.6.jar
jackson-databind-2.8.6.jar
javax.ws.rs-api-2.0.jar
jna-4.1.0.jar
jna-platform-4.1.0.jar
jpush-client-3.2.9.jar
json-2.2.1.jar
json-lib-2.4-jdk15.jar
json-parser_fat.jar
json.jar
jsoup-1.8.1.jar
jsqlparser-0.9.1.jar
jstl-1.2.jar
jstl.jar
log4j-1.2.17.jar
mailapi.jar
md5.jar
mybatis-3.2.2.jar
mybatis-paginator-1.2.15.jar
mybatis-spring-1.2.0.jar
mysql-connector-java-8.0.17.jar
neethi-3.0.1.jar
pager-taglib.jar
poi-3.7-20101029.jar
poi-examples-3.7-20101029.jar
poi-ooxml-3.7-20101029.jar
poi-ooxml-schemas-3.7-20101029.jar
poi-scratchpad-3.7-20101029.jar
pop3.jar
quartz-2.2.1.jar
quartz-all-1.8.3.jar
quartz-jobs-2.2.1.jar
servlet-api.jar
slf4j-api-1.7.5.jar
slf4j-log4j12-1.7.5.jar
slf4j-nop-1.7.5.jar
smtp.jar
spring-aop-4.3.5.RELEASE.jar
spring-aspects-4.3.5.RELEASE.jar
spring-beans-4.3.5.RELEASE.jar
spring-context-4.3.5.RELEASE.jar
spring-core-4.3.5.RELEASE.jar
spring-expression-4.3.5.RELEASE.jar
spring-jdbc-4.3.2.RELEASE.jar
spring-orm-4.3.5.RELEASE.jar
spring-tx-4.3.5.RELEASE.jar
spring-web-4.3.5.RELEASE.jar
spring-webmvc-4.3.5.RELEASE.jar
sqljdbc4.jar
sso-client-2.1.4.jar
standard-1.1.2.jar
ueditor-1.1.1.1.jar
xmlbeans-2.3.0.jar
xmlpull_1_0_5.jar
xmlschema-core-2.0.1.jar
xstream-1.4.7.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
