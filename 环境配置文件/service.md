```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:util="http://www.springframework.org/schema/util" xmlns:p="http://www.springframework.org/schema/p"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd     http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd">


    <!-- TODO 采用注解方式注入 -->
    <context:component-scan base-package="com.jd.b2b.ka.crm.admin.service"/>
    <context:component-scan base-package="com.jd.b2b.ka.crm.admin.handler"/>
    <context:component-scan base-package="com.jd.b2b.ka.crm.admin.ansytask"/>
    <context:component-scan base-package="com.jd.b2b.ka.crm.admin.risk"/>
    <context:component-scan base-package="com.jd.b2b.ka.crm.admin.cache"/>
    <context:component-scan base-package="com.jd.b2b.ka.crm.admin.mq"/>
    <context:component-scan base-package="com.jd.b2b.ka.crm.admin.user"/>
    <!--<context:component-scan base-package="com.jd.b2b.ka.crm.admin.dao"/>-->
    <bean id="employee" class="com.jd.b2b.ka.crm.admin.mq.Employee"
        init-method="init" destroy-method="destroy">
        <!--默认部门为研发部的-->
        <property name="department">
            <value>bean2:研发部</value>
        </property>

    </bean>

    <bean id="springSSOInterceptor" class="com.jd.common.springmvc.interceptor.SpringSSOInterceptor">
        <property name="loginUrl" value="${login.address}"/>
        <property name="excludePath" value="/static"/>
        <property name="ssoService" ref="ssoService"/>
        <property name="localCookieTimeout" value="28000"/>
    </bean>


    <bean id="bizHandlerInterceptor" class="com.jd.b2b.ka.crm.admin.web.servlet.BizHandlerInterceptor">
        <property name="loginUrl" value="${login.address}"/>
        <property name="loginAddress" value="${login.address}"/>
        <property name="excludePath" value="/static"/>
        <property name="ssoService" ref="ssoService"/>
        <property name="localCookieTimeout" value="28000"/>
    </bean>

    <!-- 账号注册责任链处理器-->
    <bean id="accountRegChainExecutor" class="com.jd.b2b.ka.crm.admin.filter.FilterChainExecutor">
        <property name="filterList">
            <util:list>
                <bean class="com.jd.b2b.ka.crm.admin.filter.account.RepeatPinFilter"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.account.WoYiGouFilter"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.account.InviteRegCodeFilter"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.account.NamedCompanyFilter"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.account.SpecIndustryFilter"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.account.MaBizFilter"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.account.DefaultRegFilter"/>
            </util:list>
        </property>
    </bean>


    <!-- 流程后置处理责任链处理器，目前流程较少，较多建议使用策略模式-->
    <bean id="workflowChainExecutor" class="com.jd.b2b.ka.crm.admin.filter.FilterChainExecutor">
        <property name="filterList">
            <util:list>
                <bean class="com.jd.b2b.ka.crm.admin.filter.workflow.AccountFreezeWorkflowFilter"
                      p:processKey="accountFreeze"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.workflow.AccountTransWorkflowFilter"
                      p:processKey="accountTransfer"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.workflow.NamedCompanyWorkflowFilter"
                      p:processKey="nameCustomer"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.workflow.InvoiceQualificationWorkflowFilter"
                      p:processKey="b2bInvoiceAttorney"/>
                <bean class="com.jd.b2b.ka.crm.admin.filter.workflow.NamedCompanyWorkflowFilter"
                      p:processKey="claimNameCustomer"/>
            </util:list>
        </property>
    </bean>


    <bean id="riskManagerRpcService" class="com.jd.b2b.ka.crm.admin.risk.RiskManagerRpcService">
        <property name="sysName" value="babel.ka.jd.com"/>
        <property name="userType" value="babel_reg"/>
    </bean>


    <!-- 公共线程池，注意可能任务较多，对执行时间关注度小的任务可以放入线程池执行-->
    <bean id="taskExecutor" class="org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor">
        <property name="corePoolSize" value="20"/>
        <property name="maxPoolSize" value="50"/>
        <!-- 队列最大长度 >=mainExecutor.maxSize -->
        <property name="queueCapacity" value="1000" />
        <!-- 线程池维护线程所允许的空闲时间 -->
        <property name="keepAliveSeconds" value="300" />
        <!-- 线程池对拒绝任务(无线程可用)的处理策略 -->
        <property name="rejectedExecutionHandler">
            <bean class="java.util.concurrent.ThreadPoolExecutor$CallerRunsPolicy" />
        </property>
    </bean>

    <!-- 表单验证服务-->
    <bean id="jShopFormService" class="com.jd.jshop.formvalidate.DefaultFormService" init-method="intialConfig" scope="singleton">
        <!--  多个验证json配置文件的列表 -->
        <property name="filePath">
            <list>
                <value>formvalidate/form/workflowStart.json</value>
                <value>formvalidate/form/userInfo.json</value>
                <value>formvalidate/form/account.json</value>
                <value>formvalidate/form/baQualifications.json</value>
                <value>formvalidate/form/fmsAttorney.json</value>
                <value>formvalidate/form/platformAccountReg.json</value>
            </list>
        </property>
        <!-- 全局参数配置，配置验证消息和全局参数 -->
        <property name="globalConfPath">
            <value>formvalidate/config/jsonConfig.json</value>
        </property>
        <!-- 自定义验证handler-->
        <property name="handlerMap">
            <map>
                <entry key="number">
                    <bean class="com.jd.jshop.formvalidate.handler.NumberValidateHandler" />
                </entry>
            </map>
        </property>
        <!--全局占位符配置,用来在配置中使用占位符-->
        <property name="globalParamMap">
            <map>
                <entry key="myReg" value="test"/>
            </map>
        </property>

    </bean>

      <bean id="batchAccountMap" class="java.util.HashMap">
        <constructor-arg>
            <map>
                <!-- 账号操作服务-->
                <entry key="freeze" value-ref="accountBatchFreezeServiceImpl"/>
                <entry key="unFreeze" value-ref="accountBatchUnFreezeServiceImpl"/>
                <entry key="downgrade" value-ref="accountBatchDowngradeServiceImpl"/>
                <entry key="upgrade" value-ref="accountBatchUpradeServiceImpl"/>
                <entry key="degrade" value-ref="accountDegradeFrontServiceImpl"/>
                <entry key="property" value-ref="accountBatchPropertyServiceImpl"/>
                <entry key="mount" value-ref="accountBatchMountServiceImpl"/>
                <entry key="mountMQ" value-ref="accountBatchMountMQServiceImpl"/>
            </map>
        </constructor-arg>
    </bean>
    <bean id="accountDegradeFrontServiceImpl" class="com.jd.b2b.ka.crm.admin.service.account.impl.AccountDegradeFrontServiceImpl" />
	<bean id="accountBatchFreezeServiceImpl" class="com.jd.b2b.ka.crm.admin.service.account.impl.AccountBatchFreezeServiceImpl" />
    <bean id="accountBatchUnFreezeServiceImpl" class="com.jd.b2b.ka.crm.admin.service.account.impl.AccountBatchUnFreezeServiceImpl" />
	<bean id="accountBatchDowngradeServiceImpl" class="com.jd.b2b.ka.crm.admin.service.account.impl.AccountBatchDowngradeServiceImpl"/>
	<bean id="accountBatchUpradeServiceImpl" class="com.jd.b2b.ka.crm.admin.service.account.impl.AccountBatchUpgradeServiceImpl"/>
	<bean id="accountBatchPropertyServiceImpl" class="com.jd.b2b.ka.crm.admin.service.account.impl.AccountBatchPropertyServiceImpl"/>
	<bean id="accountBatchMountServiceImpl" class="com.jd.b2b.ka.crm.admin.service.account.impl.AccountBatchMountServiceImpl"/>
	<bean id="accountBatchMountMQServiceImpl" class="com.jd.b2b.ka.crm.admin.service.account.impl.AccountBatchMountMQServiceImpl"/>
</beans>
```
