## github 账户与 ssh-key 配置
### 单账户
在`C:/Users/xxx/.ssh/`目录下，打开 gitbash，用 github 账户的邮箱生成 ssh-key：
```
ssh-keygen -t rsa -C "userone@163.com"
```
默认情况下，密钥名称为 id_rsa 和 id_rsa.pub。保存路径为`C：/Users/xxx/.ssh/`。回车即可。
默认情况下，密码为空。回车即可。
创建密钥成功后，在上述路径下可以看到生成的两个文件。
为了让 SSH 识别新的私钥，需将其添加到 SSH agent中 
```
ssh-agent bash # Could not open a connection to your authentication agent
ssh-add id_rsa
```
用记事本打开公钥 id_rsa.pub ，将内容复制，在 github 账户的 setting/SSH 标签下，创建新的 ssh ，将拷贝的内容复制进去即可。
验证：
```
ssh -T git@github.com
```
 如果能正常访问即可
## 在同一台电脑的 git 上使用多个 github 账户
创建新的账户的密钥时，修改默认名称，如：`id_rsa.yuhannah`，那么在上述路径下产生一对新的密钥。
将新的密钥添加到新的 github 账户中。
在路径中添加 config 文件，内容如下：
```
# yuhannah(yuhuan0539@163.com)
Host yuhannah.github.com
HostName github.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/id_rsa.yuhannah
User yuhannah
```
用于配置 github 账户的密钥。
问题：
链接时出现：
```
ssh -T yuhannah.github.com
yuhannah@github.com: Permission denied (publickey).
```
如果出现`Could not open a connection to your authentication agent`，按照以下顺序：
```
ssh-agent bash
ssh-add ~/.ssh/id_rsa
```

在电脑-服务中，打开 OpenSSH Authentication Agent 为启动状态。
permission denied (publickey)

4.在git的工作目录中，设置本地的用户名和邮箱

$ git config --local user.name "github用户名"
$ git config --local user.email "注册邮箱"

如果不设置用户名，则能正常提交，但提交的用户名会是global设置的用户名