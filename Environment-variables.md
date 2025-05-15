|name|type|default|desc|
|--- |--- |--- | --- |
|`MYSQL_NAME`|str |- | |
|`MYSQL_USER`|str |- | |
|`MYSQL_PASSWORD`|str |- | |
|`MYSQL_ADDRESS`|str |- | |
|`MYSQL_PORT`|int |3306 | |
|`UVICORN_PORT`|int |80 | |
|`UVICORN_LOG_LEVEL`|str |info | |
|`OP`|str |admin | |
|`SECRET_KEY`|str |- | |
|`ALGORITHM`|str |HS256 | |
|`ACCESS_TOKEN_EXPIRES`|int |5 | |
|`REFRESH_TOKEN_EXPIRES`|int |360 | |
|`REDIS_ADDRESS`|str |- | |
|`REDIS_PORT`|int |6379 | |
|`REDIS_DB`|int |0 | |
|`LIMITER_GENERAL_TIMES`|int |1 | |
|`LIMITER_GENERAL_SECONDS`|int |2 | |
|`LIMITER_LOGIN_TIMES`|int |1 | |
|`LIMITER_LOGIN_SECONDS`|int |5 | |
|`LIMITER_REFRESH_TIMES`|int |1 | |
|`LIMITER_REFRESH_SECONDS`|int |60 | |
|`LIMITER_CHANGE_PASSWORD_TIMES`|int |5 | |
|`LIMITER_CHANGE_PASSWORD_SECONDS`|int |86400 | |
|`TEMP_BAN_CHANGE_PASSWORD_SECONDS`|int |86400 | |