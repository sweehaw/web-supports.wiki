## New
Add Dynamodb appender

pom.xml
```
<dependency>
    <groupId>io.github.sweehaw</groupId>
    <artifactId>web-supports</artifactId>
    <version>0.0.8</version>
</dependency>
```

application.properties
```
secretKey=
accessKey=
```

logback.xml
```
<appender name="dynamodb" class="io.github.sweehaw.websupports.appender.DynamoDbLogbackAppender">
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