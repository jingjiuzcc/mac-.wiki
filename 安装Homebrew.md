# 下载
## 一、外网环境下
```
中途按回车键输入密码即可
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
## 二、国内环境下

+ 获取install文件并编辑
```
cd ~
curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install >> brew_install

vim brew_install
```
+ 修改安装文件
```
#BREW_REPO = "https://github.com/Homebrew/brew".freeze
BREW_REPO = "https://mirrors.aliyun.com/homebrew/brew.git".freeze
#CORE_TAP_REPO = "https://github.com/Homebrew/homebrew-core".freeze
CORE_TAP_REPO = "https://mirrors.aliyun.com/homebrew/homebrew-core.git".freeze
```