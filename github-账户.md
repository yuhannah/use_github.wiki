## 创建 github 账户
在`C:/Users/xxx/.ssh/`目录下，用 github 账户的邮箱生成 ssh 密钥：
```
ssh-keygen -t rsa -C "one@gmail.com"
```
默认情况下，密钥名称为 id_rsa 和 id_rsa.pub。保存路径为`C：/Users/xxx/.ssh/`
默认情况下，密码为空。
创建密钥成功后，在上述路径下可以看到生成的两个文件。
用记事本打开公钥 id_rsa.pub ，将内容复制，在 github 账户的 setting/SSH 标签下，创建新的 ssh ，将拷贝的内容复制进去即可。

## 在同一台电脑的 git 上使用多个 github 账户
创建新