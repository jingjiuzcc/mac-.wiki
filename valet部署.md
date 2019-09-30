# 一、安装valet
### 1、下载
```
composer global require laravel/valet
```
### 2、将.composer/vendor/bin加入全局变量
```
sudo echo 'export PATH="$HOME/.composer/vendor/bin:$PATH"' >> /etc/profile 
source /etc/profile
```
### 3、若使用zsh，则vim .zshrc添加
```
source /etc/profile
```

# 二、使用
生成.test域名
```
cd hello/
valet link hello
```
查看与删除域名
```
valet links

valet unlink hello
```
