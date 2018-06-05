## New
Add Dynamodb appender

***
```
<appender name="DYNAMODB" class="com.rh.tools.MyDynamoDBLogbackAppender">
    <dynamodbCredentialFilePath>application.properties</dynamodbCredentialFilePath>
    <dynamodbEndpoint>dynamodb.xxx.amazonaws.com</dynamodbEndpoint>
    <outputTableName>tableName</outputTableName>
    <instanceName>instanceName</instanceName>
    <maxQueueSize>999</maxQueueSize>

    <layout class="ch.qos.logback.classic.PatternLayout">
        <pattern>%m%n</pattern>
    </layout>
</appender>
```