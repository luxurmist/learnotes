# Linux

## Shell

### 文件与目录
```bash
pwd                         # 当前目录
ls -lah                     # 详细列表，含隐藏文件，大小易读
ls -lt                      # 按修改时间排序
cd /etc                     # 进入目录
cd -                        # 返回上一次目录
cd ~                        # 回到用户家目录

mkdir -p /data/app/logs     # 递归创建目录
touch a.txt                 # 创建空文件或更新时间
cp file.txt /tmp/           # 复制文件
cp -a source/ dest/         # 递归复制并保留权限、时间等属性
mv old.txt new.txt          # 移动或重命名
rm file.txt                 # 删除文件
rm -rf /tmp/test            # 递归强制删除目录，先确认路径

ln -s /opt/app/v1 /opt/app/current   # 创建软链接
stat file.txt               # 查看文件属性
file file.txt               # 查看文件类型
realpath file.txt           # 显示绝对路径
tree -L 2                   # 树形显示，需安装 tree
```

### 查看文件与文本管理
```bash
cat -n file.txt             # 显示内容并带行号
less /var/log/syslog        # 分页查看，/ 搜索，n 下一个，q 退出
head -n 20 file.txt         # 前 20 行
tail -n 50 file.txt         # 后 50 行
tail -f /var/log/syslog     # 实时跟踪日志
wc -l file.txt              # 统计行数
nl file.txt                 # 显示行号

grep "error" file.log
grep -i "fail" file.log                 # 忽略大小写
grep -v "^#" config.conf                # 排除注释行
grep -E "error|fail|timeout" file.log   # 扩展正则
grep -rn "listen" /etc/nginx/           # 递归搜索并显示行号
grep -rn "8080" /etc/ --include="*.conf"

sed -n '1,20p' file.txt                 # 查看前 20 行
sed 's/old/new/g' file.txt              # 替换输出到屏幕
sed -i.bak 's/old/new/g' file.txt       # 修改文件并保留 file.txt.bak

awk -F: '{print $1, $3}' /etc/passwd    # 以 : 分隔，取第 1、3 列
awk '{sum += $1} END {print sum}' num.txt

sort file.txt
sort -nr num.txt                        # 数字降序
uniq -c                                 # 相邻重复行计数
sort file.txt | uniq -c | sort -nr      # 词频统计
cut -d: -f1 /etc/passwd                 # 取第一列
diff -u old.conf new.conf               # 比较文件差异

cmd > out.log                  # 覆盖输出
cmd >> out.log                 # 追加输出
cmd 2>&1                       # 标准错误合并到标准输出
cmd > out.log 2>&1             # 正确和错误都写入日志
cmd | grep error               # 管道过滤
cmd | tee out.log              # 输出到屏幕同时写入文件
```

```bash

```

```bash

```

```bash

```

```bash

```

```bash

```
