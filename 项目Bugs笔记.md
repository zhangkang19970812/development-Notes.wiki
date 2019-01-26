1. springBoot项目启动失败：报错为：**Access to DialectResolutionInfo cannot be null when 'hibernate.dialect' not set**：该错误是在SpringBoot版本为1.0版本，而连接的mysql版本为最新的8.0版本，并且使用spring-boot-starter-data-jpa来操作数据库的情况下，
项目没有设置Hibernate SQL方言导致。
解决方法：在项目配置文件中加入：

   `spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect`

2. 项目连接MySQL运行报错**The server time zone value 'ÖÐ¹ú±ê×¼Ê±¼ä' is unrecognized or represents more……**：该错误是time zone时区错误，mysql默认使用SYSTEM（美国时间），而中国要比美国迟8个小时。
解决方法：采用+8:00格式
使用root用户登录mysql，输入

   `set global time_zone=’+8:00’;`

