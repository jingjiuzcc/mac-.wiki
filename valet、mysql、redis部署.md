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

# 安装mysql

1. 进入官网进入 MySQL Community (GPL) Downloads »
2. 选择MySQL Community Server进行下载
3. 安装后mysql的路径为/usr/local/mysql/bin/mysql，添加进全局变量即可全局使用。
## 安装navicat
满14天后删除以下文件夹即可
```
/Users/ivory/Library/Application Support/PremiumSoft CyberTech
```
# redis部署
+ 安装
```
brew install redis
```
+ 启动
```
brew servises start redis
```
+ 进入客户端
```
redis-cli
```
