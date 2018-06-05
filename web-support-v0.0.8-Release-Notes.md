## New
Add Dynamodb appender
<code>
<appender name="DYNAMODB" class="com.rh.tools.MyDynamoDBLogbackAppender">
    <dynamodbCredentialFilePath>${dynamodbCredentialFilePath}</dynamodbCredentialFilePath>
    <dynamodbEndpoint>${dynamodbEndpoint}</dynamodbEndpoint>
    <outputTableName>${dynamodbOutputTableName}</outputTableName>
    <instanceName>${dynamodbInstanceName}</instanceName>
    <maxQueueSize>${dynamodbMaxQueueSize}}</maxQueueSize>

    <layout class="ch.qos.logback.classic.PatternLayout">
        <pattern>%m%n</pattern>
    </layout>
</appender>
</code>