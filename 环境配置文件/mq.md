```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jmq="http://code.jd.com/schema/jmq"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
	http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
	http://code.jd.com/schema/jmq
   http://code.jd.com/schema/jmq/jmq-1.0.xsd">

    <jmq:transport id="ka_crm" address="${jmq.address}" user="${jmq.user}" password="${jmq.password}" app="${jmq.appname}"/>
    <jmq:transport id="ka_crm_company" address="${jmq.company.address}"  user="${jmq.company.user}" password="${jmq.company.password}" app="${jmq.company.appname}"/>

    <!-- 消费者-->
    <!-- mq listener -->
    <jmq:consumer id="consumer" transport="ka_crm">
        <!-- <jmq:listener topic="businessReg" listener="registerAccountListener"/> -->
        <jmq:listener topic="${jmq.instanceChange.topic}" listener="workflowInstanceChangeListener"/>
    </jmq:consumer>

    <jmq:consumer id="consumer_company" transport="ka_crm_company">
        <jmq:listener topic="${jmq.corp_reg_user_topic}" listener="registerAccountListener"/>
    </jmq:consumer>

    <!-- 账号注册MQ处理监听器 -->
    <bean id="registerAccountListener" class="com.jd.b2b.ka.crm.admin.mq.DefaultMessageListener" name="账号注册MQ监听器">
        <property name="messageHandler" ref="registerAccountMessageHandler"/>
    </bean>
    <!-- 账号注册消息处理器-->
    <bean id="registerAccountMessageHandler" class="com.jd.b2b.ka.crm.admin.mq.handler.impl.RegisterAccountMessageHandler"/>


    <!-- 流程最终状态MQ处理监听器 -->
    <bean id="workflowInstanceChangeListener" class="com.jd.b2b.ka.crm.admin.mq.DefaultMessageListener" name="流程状态监听器">
        <property name="messageHandler" ref="workflowInstanceMessageHandler"/>
    </bean>
    <!-- 流程最终状态消息处理器-->
    <bean id="workflowInstanceMessageHandler" class="com.jd.b2b.ka.crm.admin.mq.handler.impl.WorkflowInstanceMessageHandler"/>






    <!-- 生产者-->


    <jmq:producer id="babelProducer" retryTimes="2" transport="ka_crm"/>



    <!-- 增票资质同步MQ生成器 -->
    <bean id="qualificationSyncMessageProducer"
          class="com.jd.b2b.ka.crm.admin.mq.producer.QualificationSyncMessageProducer">
        <property name="topic"  value="${jmq.babel_qualification_sync_topic}"/>
        <property name="producer" ref="babelProducer"/>
    </bean>


    <!-- 账号变动MQ -->
    <bean id="accountTransMessageProducer"
          class="com.jd.b2b.ka.crm.admin.mq.producer.AccountTransMessageProducer">
        <property name="topic"  value="${jmq.account_changed_topic}"/>
        <property name="producer" ref="babelProducer"/>
    </bean>


    <!-- 日志记录jmq -->
    <bean id="logRecordMessageProducer"
          class="com.jd.b2b.ka.crm.admin.mq.producer.LogRecordMessageProducer">
        <property name="topic"  value="${jmq.log_record}"/>
        <property name="producer" ref="babelProducer"/>
    </bean>



</beans>
```
