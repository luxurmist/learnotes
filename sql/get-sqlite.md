# SQLite

## 命令

### 点命令
```shell
.help               列出所有点命令
.open test.db       打开/创建数据库文件
.quit               退出
.tables             列出所有表
.schema             查看所有表的建表语句
.show               显示当前所有设置

.dump               导出完整数据库到文件
    #$sqlite3 testDB.db .dump > testDB.sql
    #恢复 $sqlite3 testDB.db < testDB.sql
```