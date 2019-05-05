# 映射关系

| Mysql      | Hive      | comment        |
| :--------- | :-------- | :------------- |
| BIT        | TINYINT   |                |
| TINYINT    | TINYINT   |                |
| SMALLINT   | SMALLINT  |                |
| MEDIUMINT  | INT       |                |
| INT        | INT       |                |
| INTEGER    | INT       |                |
| BIGINT     | BIGINT    |                |
| FLOAT      | DECIMAL   |                |
| DOUBLE     | DECIMAL   |                |
| DECIMAL    | DECIMAL   |                |
| DATE       | DATE      |                |
| DATETIME   | TIMESTAMP |                |
| TIMESTAMP  | TIMESTAMP |                |
| TIME       | VARCHAR   | 没有 TIME 类型 |
| VARCHAR    | VARCHAR   |                |
| CHAR       | VARCHAR   |                |
| TINYBLOB   | BINARY    |                |
| BLOB       | BINARY    |                |
| MEDIUMBLOB | BINARY    |                |
| LONGBLOB   | BINARY    |                |
| TINYTEXT   | STRING    |                |
| TEXT       | STRING    |                |
| MEDIUMTEXT | STRING    |                |
| LONGTEXT   | STRING    |                |

# 注意
1. hive 这里不支持 DROP COLUMN