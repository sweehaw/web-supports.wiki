## New
Add Dynamodb appender

application.properties
```
secretKey=
accessKey=
```

logback.xml
```
<appender name="dynamodb" class="io.github.sweehaw.websuppports.appender.MyDynamoDBLogbackAppender">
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