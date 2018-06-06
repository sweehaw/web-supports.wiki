## Update DynamoDbLogbackAppender
update the filed name becoz the field name are too long.
* dynamodbCredentialFilePath -> filePath
* dynamodbEndpoint -> endPoint
* outputTableName -> tableName

## Get Start
pom.xml
```
<dependency>
    <groupId>io.github.sweehaw</groupId>
    <artifactId>web-supports</artifactId>
    <version>0.0.9</version>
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
    <filePath>application.properties</filePath>
    <endPoint>dynamodb.xxx.amazonaws.com</endPoint>
    <tableName>tableName</tableName>
    <instanceName>instanceName</instanceName>
    <maxQueueSize>999</maxQueueSize>

    <layout class="ch.qos.logback.classic.PatternLayout">
        <pattern>%m%n</pattern>
    </layout>
</appender>
```