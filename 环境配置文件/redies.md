```xml

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd"
       default-autowire="byName">


    <bean id="configClient" class="com.jd.jim.cli.config.client.ConfigLongPollingClientFactoryBean"/>

    <bean id="jimClient" class="com.jd.jim.cli.ReloadableJimClientFactoryBean">
        <property name="configClient" ref="configClient"/>
        <property name="jimUrl" value="${redis.jimdb.jimUrl}"/>
    </bean>

    <bean id="jdRedisUtils" class="com.jd.b2b.ka.crm.common.cache.impl.JdCloudRedisUtilsImpl">
        <property name="jimClient" ref="jimClient"/>
    </bean>


    <bean id="redisLockTemplate" class="com.jd.b2b.ka.crm.common.lock.RedisLockTemplate">
        <property name="jdRedisUtils" ref="jdRedisUtils"/>
    </bean>

</beans>

```
