

    `<appender name="DYNAMODB" class="com.rh.tools.MyDynamoDBLogbackAppender">

        <dynamodbCredentialFilePath>${dynamodbCredentialFilePath}</dynamodbCredentialFilePath>
        <dynamodbEndpoint>${dynamodbEndpoint}</dynamodbEndpoint>
        <outputTableName>${dynamodbOutputTableName}</outputTableName>
        <instanceName>${dynamodbInstanceName}</instanceName>
        <maxQueueSize>${dynamodbMaxQueueSize}}</maxQueueSize>

        <layout class="ch.qos.logback.classic.PatternLayout">
            <pattern>%m%n</pattern>
        </layout>
    </appender>

    <logger name="org.springframework" level="ERROR">
        <appender-ref ref="DYNAMODB"/>
    </logger>
    <logger name="com.rh" level="DEBUG">
        <appender-ref ref="DYNAMODB"/>
    </logger>`