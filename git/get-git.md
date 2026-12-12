# Git使用

---
## 常用命令

### 配置用户信息
```text
git config --global user.name "name"
git config --global user.email e@mail.com
```

### 生成SSH密钥
```text
ssh-keygen -t ed25519 -C "your_email@example.com"
```

### 验证安装
```text
git --version
git config --list
```

### 克隆仓库
```text
git clone https://github.com/luxurmist/learnotes.git
cd learnotes
```

### 创建分支
```text
git switch -c new-feature
```

## 暂存文件
```text
git add filename
git add .
```

## 提交更改
```text
git commit -m "message"
```

## 拉取更新
```text
git pull origin main
git pull origin new-feature
```

## 推送更新
```text
git push
```

## 在远程创建同名分支并推送，同时设置上游
```text
git push -u origin new-feature
```

## 合并分支
```text
git switch main
git pull
git merge new-feature
```

## 删除已合并的分支
```text
git branch -d new-feature
```

## 删除远程分支
```text
git push origin --delete new-feature
```