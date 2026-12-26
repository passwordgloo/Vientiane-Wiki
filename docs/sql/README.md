---
title: SQL语法
createTime: 2026/07/22 22:13:04
permalink: /sql/
---
## SQL

数据库是存放专门存放和管理数据的库。数据以数据表的形式呈现

数据表中的每一行就相当于一本书，每一列就相当于这本书的属性，比如书的名称、书的出版日期等等。

SQL是一种用于管理、操作和查询数据库的标准化语言，被广泛应用于各种类型的数据库，如 MySQL、PostgreSQL、Oracle、Microsoft SQL Server 等。

*[SQL]: Structured Query Language

## 书写规范

> [!warning]
>
> Windows 系统不区分文件名大小写，但是在Linux上，文件名区分大小写，所以建议统一大小写风格，避免输入报错
>
> Mysql 字符串上单引号和双引号没区别，但是Snowflake， Databend, PostgreSQL有许多区别

1. 关键字建议大写，比如 `SELECT`、 `FROM`

2. 数据库名、表名、表别名、字段名、字段别名等全部小写

3. SQL语句必须以  `;` 结尾
4. 表名不允许使用 反引号，双引号包裹
5. 对象名（表名、列名、函数名、视图名、序列名等对象名称）规范，对象名务必只使用小写字母，下划线，数字。不要以数字开头