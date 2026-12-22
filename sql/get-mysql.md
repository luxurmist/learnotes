# MySQL

## 基础

### SQL四个分类
```text
DDL 数据定义，管表本身
DML 数据操作，管表数据
DQL 数据查询，管查数据
DCL 数据控制，用户权限
```

### MySQL命令
```sql
-- 连接到 MySQL 数据库
mysql -u 用户名 -p
-- 查看版本
SELECT VERSION();
```

### 完整书写顺序
```sql
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
LIMIT
```

### 完整执行顺序
```sql
FROM
WHERE
GROUP BY
HAVING
SELECT
ORDER BY
LIMIT
```

### 导入
```sql
CREATE DATABASE test_db;
USE test_db;
source /home/test/test.sql
```

### 基础数据库操作
```sql
-- 创建数据库
CREATE DATABASE IF NOT EXISTS test_db;

-- 查看数据库
SHOW DATABASES;

-- 删除数据库
DROP DATABASE test_db;

-- 进入数据库
USE test_db;

-- 查看当前库
SELECT DATABASE();

```

### 基础表操作
```sql
-- 创建表
CREATE TABLE IF NOT EXISTS table_demo (
    id INT,
    name VARCHAR(50),
    cont INT
)

-- 查看有哪些表
SHOW TABLES;

-- 查看表结构
DESC table_demo;

-- 查看建表语句
SHOW CREATE TABLE table_demo;

-- 删除表
DROP TABLE table_demo1, table_demo2;

```

### 数据类型
```text
整数
TINYINT 1 Bytes
INT     4 Bytes
BIGINT  8 Bytes
非负数 类型后加 UNSIGNED

浮点
FLOAT   4 Bytes
DOUBLE  8 Bytes
十进制小数 DECIMAL(总数位,小数位)

字符
CHAR(X)     255     定长
VARCHAR(X)  65535   变长
BLOB        65535   二进制形式长文本
TEXT        35535   长文本
BOLB、TEXT前缀 TINY 255 MEDIUM 1600万 LONG 40亿

时间
DATE YYYY-MM-DD
TIME 'HH:MM:SS'
YEAR YYYY
DATETIME 'YYYY-MM-DD hh:mm:ss'
TIMESTAMP 时间戳
```

### 约束
```test
写在类型后
非空    NOT NULL
唯一    UNIQUE
联合唯一UNIQUE(x,x)
默认值  DEFAULT 1 默认值1，字符串加单引号

主键    PRIMARY KEY
一张表只有一个主键，不能为空，不能重复

自增    AUTO_INCREMENT

检查约束
CHECK (age >=0 AND age <= 150)
```

### 注释
```text
列注释逗号前, 表注释分号前;
COMMENT '说明'
```

### 修改表结构
```text
ALTER TABLE table_demo
添加    ADD age TINYINT AFTER id; 放在id列后
修改    MODIFY name VARCHAR(100); 整个定义要重写
改列名  CHANGE name name_new VARCHAR(100); 要写类型
删列    DROP age;
改表名  RENAME TO new_table_demo;
```

### 添加数据
```sql
INSERT INTO table_name 
(column1, column2, column3, ...)
VALUES 
(value1, value2, value3, ...),
(value1, value2, value3, ...),
(value1, value2, value3, ...);
```

### 修改数据
```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;

安全更新模式
SET SQL_SAFE_UPDATES = 1;
```

### 删除数据
```sql
DELETE FROM table_name
WHERE condition;
```

### 清空数据
```sql
TRUNCATE TABLE table_name;
```

### 查询数据
```sql
SELECT [DISTINCT] column1 [AS 'xx'], column2, ...
FROM table_name
[WHERE condition]
[ORDER BY column_name [ASC | DESC]]
[LIMIT number];

DISTINCT  去重
AS 别名
```

### 查询条件
```sql
=
!=
>
<
>=
<=

AND
OR
NOT

BETWEEN 0 AND 100 -- >=0 <=100

IN ('xxx','xxx')

LIKE '%com' 模糊查询，%零个或多个，_一个，不区分大小写

IS NULL
IS NOT NULL
```

### 结果排序
```sql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1 [ASC | DESC], column2 [ASC | DESC], ...;

ASC 升序 默认
DESC 降序
```

### 限制条数
```sql
LIMIT 10 只要前10行
LIMIT 5 15 6行开始，取15行
```

### 书写顺序与执行顺序
```text
SELECT -> FROM -> WHERE -> ORDER BY -> LIMIT
FROM -> WHERE -> SELECT -> ORDER BY -> LIMIT
AS在 ORDER BY 可用，WHERE 不可用
```

### 聚合函数
```text
SELECT function(*) FROM table_name;

COUNT()     统计行数或非 NULL 值数量
SUM()       对数值列求和
AVG()       计算平均值
MAX()/MIN() 求最大值与最小值
```

### 结果分组
```sql
SELECT column1, count(column2)
FROM table_name
WHERE condition
GROUP BY column1 HAVING count(column2) > 5
ORDER BY column1;

HAVING  分组后筛选
```

## 函数

### 字符串函数
```sql
CONCAT(s1,s2...sn)  字符串 s1,s2 等多个字符串合并为一个字符串
CHAR_LENGTH(s)      返回字符串 s 的字符数
LENGTH(s)           返回字符串 s 的字节数
SUBSTRING(s, 1, 3)  截取，第1个开始取3个
REPLACE(s, s1, s2)  将字符串 s2 替代字符串 s 中的字符串 s1
TRIM(s)             去掉字符串 s 开始和结尾处的空格
UPPER(s)            将字符串转换为大写
LOWER(s)            将字符串转换为小写
LPAD(s1,len,s2)     在字符串 s1 的开始处填充字符串 s2，使字符串长度达到 len
```

### 数值函数
```sql
ROUND(x [,y])       返回离 x 最近的整数，可选参数 y 表示要四舍五入的小数位数，如果省略，则返回整数
FLOOR(x)            返回小于或等于 x 的最大整数
CEIL(x)             返回大于或等于 x 的最小整数
MOD(x,y)            返回 x 除以 y 以后的余数
RAND()              返回 0 到 1 的随机数
```

### 日期函数
```sql
NOW()               返回当前日期和时间
CURDATE()           返回当前日期
CURTIME()           返回当前时间
YEAR(d)             返回年份
MONTH(d)            返回月份
DAY(d)              返回日期

DATE_FORMAT(d,f)    按表达式 f 的要求显示日期 d
%Y 年
%m 月
%d 日
%H 时
%i 分
%s 秒
DATEDIFF(d1,d2)     计算日期 d2 到 d1 之间相隔的天数
DATE_ADD(d，INTERVAL expr type) 计算起始日期 d 加上一个时间段后的日期
type: YEAR MONTH DAY HOUR MINUTE SECOND
DATE_SUB(d, INTERVAL expr type) 减去
```

### 条件函数
```sql
IF(expr,v1,v2)      如果表达式 expr 成立，返回结果 v1；否则，返回结果 v2
IFNULL(v1,v2)       如果 v1 的值不为 NULL，则返回 v1，否则返回 v2

CASE expression
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
   ...
    WHEN conditionN THEN resultN
    ELSE result
END
```

### JSON函数
```sql

```

### 窗口函数
```sql
为结果集中的每一行分配一个连续的不重复整数序号
ROW_NUMBER() OVER (
    [PARTITION BY expr1, expr2,...]
    ORDER BY expr1 [ASC | DESC], expr2,...
)
PARTITION BY    将结果集划分为分区
ORDER BY        对每个分区中的行进行排序

RANK() OVER() 名次可重复且跳号
DENSE_RANK() OVER() 名次可重复且不跳号

```

## 外键约束
```sql
[CONSTRAINT [symbol]] FOREIGN KEY
    [index_name] (col_name, ...)
    REFERENCES tbl_name (col_name,...)
    [ON DELETE reference_option]
    [ON UPDATE reference_option]

reference_option:
    RESTRICT | CASCADE | SET NULL | NO ACTION | SET DEFAULT
```

## 多表查询

### 内连接
```sql
SELECT column1, column2, ...
FROM table1
INNER JOIN table2 ON table1.column_name = table2.column_name;
```

### 外连接
```sql
SELECT column1, column2, ...
FROM table1
LEFT JOIN table2 ON table1.column_name = table2.column_name;

SELECT column1, column2, ...
FROM table1
RIGHT JOIN table2 ON table1.column_name = table2.column_name;
```

### UNION连接
```sql
SELECT column1, column2, ...
FROM table1
WHERE condition1
UNION
SELECT column1, column2, ...
FROM table2
WHERE condition2
[ORDER BY column1, column2, ...];
```

### 子查询
```sql
子查询是嵌套在另一条 SQL 中的 SELECT 语句，必须用括号括起来

IN 可以处理子查询返回多行的情况

EXISTS 只判断子查询是否有结果，SELECT 1 只是习惯写法，写 SELECT * 结果也一样，只关心有没有行，不关心列

> ANY：大于其中最小值即可
> ALL：必须大于其中最大值

子查询里有 NULL 时，ANY、ALL 可能得到 UNKNOWN，需要特别小心

FROM 中的派生表必须起别名

标量子查询：1 行 1 列，0 行为 NULL
列子查询：1 列多行，用 IN、NOT IN、ANY、ALL
行子查询：1 行多列，左右列数必须一致
表子查询：用在 FROM 中，必须有别名

只判断存在用 EXISTS 或 IN，需要子查询表的字段时用 JOIN
```

## 事务

```sql
-- 开启事务
START TRANSACTION; -- BEGIN
-- 提交事务
COMMIT;
-- 回滚事务
ROLLBACK;

-- ACID
A 原子性
C 一致性
I 隔离性
D 持久性 

-- 隔离级别
READ UNCOMMITTED 读未提交
READ COMMITTED  读已提交 不会脏读
REPEATABLE READ  可重复读 默认
SERIALIZABLE  串行化 不会幻读

-- 查看隔离级别
SELECT @@transaction_isolation

-- 保存点
SAVEPOINT name;
POLLBACK name;
```

## 索引
```sql
CREATE INDEX index_name
ON table_name (column1 [ASC|DESC], column2 [ASC|DESC], ...);

DROP INDEX index_name ON table_name;

SHOW INDEX FROM table_name\G

-- 查看执行计划
EXPLAIN

-- 联合索引遵循最左前缀法则
```

## 慢查询日志
```sql
@@slow_query_log 1开0关
@@long_query_time 默认10s
@@datadir 数据库目录
```

## 视图
```sql
CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

## 变量
```sql
以@开头
SELECT AVG(price) INTO @vag_price FROM table_name;
SET @avg = (SELECT AVG(price) FROM table_name);

生命周期为一次MySQL连接

用户变量 @
系统变量 @@
局部变量 DECLARE i INT; -- 只能写在存储过程中
```
## 存储过程
```sql
存储在数据库里的一段SQL程序

DELIMITER end_label
CREATE
    [DEFINER = { user | CURRENT_USER }]
　PROCEDURE sp_name ([proc_parameter[,...]])
    [characteristic ...] routine_body
 
proc_parameter:
    [ IN | OUT | INOUT ] param_name type
 
characteristic:
    COMMENT 'string'
  | LANGUAGE SQL
  | [NOT] DETERMINISTIC
  | { CONTAINS SQL | NO SQL | READS SQL DATA | MODIFIES SQL DATA }
  | SQL SECURITY { DEFINER | INVOKER }
 
routine_body:
　　Valid SQL routine statement
 
[begin_label:] BEGIN
　　[statement_list]
　　　　……
END end_label
DELIMITER ;


CALL sp_name();

```

## 触发器
```sql
-- 创建触发器
DELIMITER //
CREATE TRIGGER 触发器名
触发时机(BEFORE/AFTER) 触发事件(INSERT/UPDATE/DELETE)
ON 表名 FOR EACH ROW  -- FOR EACH ROW：行级触发器（每操作一行触发一次）
BEGIN
    -- 触发器逻辑（可使用 NEW/OLD 关键字引用数据）
    -- NEW：INSERT/UPDATE 时，代表“新数据”
    -- OLD：UPDATE/DELETE 时，代表“旧数据”
END //
DELIMITER ;

-- 查看触发器（所有触发器存储在 information_schema.TRIGGERS 表中）
SELECT * FROM information_schema.TRIGGERS WHERE TRIGGER_NAME = '触发器名';

-- 删除触发器
DROP TRIGGER IF EXISTS 触发器名;
```

## 用户管理
```sql
-- 创建用户
CREATE USER 'username'@'host' IDENTIFIED BY 'password';
-- host：指定用户可以从哪些主机连接。localhost 仅允许本地连接，% 允许从任何主机连接。

-- 授权
GRANT privileges ON database_name.* TO 'username'@'host';
-- privileges：所需的权限，ALL PRIVILEGES、SELECT、INSERT、UPDATE、DELETE 等。

-- 刷新权限
FLUSH PRIVILEGES;

-- 查看用户权限
SHOW GRANTS FOR 'username'@'host';

-- 撤销权限
REVOKE privileges ON database_name.* FROM 'username'@'host';

-- 删除用户
DROP USER 'username'@'host';

-- 修改用户密码
ALTER USER 'username'@'host' IDENTIFIED BY 'new_password';

-- 忘记root密码
sudo systemctl stop mysql
sudo tee /var/lib/mysql/mysql-init.sql >/dev/null <<'EOF'
ALTER USER 'root'@'localhost' IDENTIFIED BY '这里换成强密码';
EOF
sudo chmod 600 /var/lib/mysql/mysql-init.sql
sudo -u mysql mysqld --init-file=/var/lib/mysql/mysql-init.sql
sudo rm -f /var/lib/mysql/mysql-init.sql
```

## 备份与恢复
```shell
mysqldump -u username -p database_name > output_file.sql
mysql -u username -p database_name your_database < output_file.sql
```
