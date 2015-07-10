在cas-overlay基础上, 根据文档配置的服务管理服务端。
管理员通过该服务，注册、编辑、删除、查看客户端服务。
cas文档：http://jasig.github.io/cas/4.0.x/index.html
cas构建基础：https://github.com/lansheng228/cas-overlay
构建命令：mvn clean package
将生成的war包，放到/var/lib/tomcat7/webapps/下， 重启tomcat。
访问https://localhost:8443/management
账户: simba
密码：simba

分为两个war包：cas.war提供cas认证功能；management.war提供服务管理功能。
该配置中，所有服务都在内存中，实际项目中需要存储在数据库或者json文件中。
