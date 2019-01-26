1. SpringBoot项目启动失败：**报错为：Access to DialectResolutionInfo cannot be null when 'hibernate.dialect' not set：**该错误是在SpringBoot版本为1.0版本，而连接的mysql版本为最新的8.0版本，并且使用spring-boot-starter-data-jpa来操作数据库的情况下，
项目没有设置Hibernate SQL方言导致。
解决方法：在项目配置文件中加入：
