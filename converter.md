# 转化器

## 简介

转化器的目的其实是为了把 canal 中的 mysql 中 sql 语句转化到不同数据库上执行，举个例子添加一个列：  
Mysql: `alter table TABLE_NAME add column NEW_COLUMN_NAME varchar(20);`  
oracle: `alter table TABLE_NAME ADD (NEW_COLUMN_NAME nvarchar2(20));`  
不同数据库的 sql 对添加列发现其实是不一样的， 这个就是需要转化器进行转换。
