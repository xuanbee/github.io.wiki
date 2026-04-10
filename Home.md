# 生产公钥私钥
## 终端
右键 Git Bash Here 
## 默认
ssh-keygen -t rsa -C "xuanbee007@163.com" 
## 对应
ssh-keygen -t rsa -f ~/.ssh/id_rsa.github -C "xuanbee007@163.com"

# 将以下公钥的内容作为你的ssh key 配置到 github 上

cat ~/.ssh/id_rsa.github.pub

# 设置与github通讯时，使用刚刚生成的ssh key

vi ~/.ssh/config

```
Host github 
Hostname github.com
IdentityFile ~/.ssh/id_rsa.github
User bixuan

Host gitee
Hostname gitee.com
IdentityFile ~/.ssh/id_rsa.gitee
User bixuan
```
