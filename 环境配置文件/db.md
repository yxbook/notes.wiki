```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:aop="http://www.springframework.org/schema/aop"
	xmlns:tx="http://www.springframework.org/schema/tx"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
						http://www.springframework.org/schema/beans/spring-beans.xsd
						http://www.springframework.org/schema/tx
                		http://www.springframework.org/schema/tx/spring-tx.xsd
                     	http://www.springframework.org/schema/aop
                     	http://www.springframework.org/schema/aop/spring-aop.xsd">

	<bean id="parentDataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
		<property name="maxActive" value="30" />
        <property name="initialSize" value="2" />
        <property name="maxWait" value="30000" />
        <property name="maxIdle" value="30" />
        <property name="minIdle" value="1" />
        <property name="testOnBorrow" value="false"></property>
        <property name="testWhileIdle" value="true"></property>
        <property name="validationQuery" value="select 1"></property>
        <property name="timeBetweenEvictionRunsMillis"><value>30000</value></property>  
        <property name="numTestsPerEvictionRun"><value>10</value></property>
        <property name="minEvictableIdleTimeMillis" value="30000"></property>
	</bean>


	<bean id="dataSource" parent="parentDataSource">
		<property name="driverClassName" value="com.mysql.jdbc.Driver" />
		<property name="url" value="${vip.mysql.wr.jdbc.url}" />
		<property name="username" value="${vip.mysql.wr.jdbc.username}" />
		<property name="password" value="${vip.mysql.wr.jdbc.password}" />
	</bean>



	 <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">  
    	<property name="dataSource" ref="dataSource" />  
	</bean>


	<!-- 启动spring事务注解，事务注解尽在此 -->
	<tx:annotation-driven transaction-manager="transactionManager" />



	<!-- SQL执行监控，大客户工具包-->
	<bean id="monitorDataSource" class="com.jd.ka.commons.db.monitor.base.SqlMonitorDataSource">
		<!-- 实际数据源 -->
		<constructor-arg ref="dataSource"/>
		<!-- 配置参数 -->
		<constructor-arg>
			<bean class="com.jd.ka.commons.db.monitor.Configuration">
				<property name="monitor">
					<!-- 将监控数据导入UMP -->
					<bean class="com.jd.ka.commons.db.monitor.UMPProfiler">
						<constructor-arg value="b2b-sqlmontor"/>
						<constructor-arg value="ka-crm-admin"/>
					</bean>
				</property>
				<!-- 要监控的包名 -->
				<property name="pack" value="com.jd.b2b.ka.crm.admin.manager"/>
			</bean>
		</constructor-arg>
	</bean>



	<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
		<property name="configLocation" value="classpath:mybatis_configuration.xml" />
		<property name="dataSource" ref="monitorDataSource" />
		<property name="mapperLocations" value="classpath*:sqlmap/**/*.xml"/>
	</bean>

	<bean id="mapperScanner" class="org.mybatis.spring.mapper.MapperScannerConfigurer">
		<property name="basePackage" value="com.jd.b2b.ka.crm.admin.dao" />
		<property name="sqlSessionFactoryBeanName" value="sqlSessionFactory"/>
	</bean>

</beans>

```
