# MySQL

## 基础

### SQL四个分类
```text
DDL 数据定义，管表本身
DML 数据操作，管表数据
DQL 数据查询，管查数据
DCL 数据控制，用户权限
```

### 查看版本
```sql
SELECT VERSION();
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

### 删除数据
```sql

```

### 删除数据
```sql

```

### 删除数据
```sql

```