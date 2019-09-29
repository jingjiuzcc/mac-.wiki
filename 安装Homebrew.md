# 一、下载
## 1、外网环境下
```
中途按回车键输入密码即可
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
## 2、国内环境下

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

#CORE_TAP_REPO = "https://github.com/Homebrew/homebrew-core".freeze(新版本可能没有这句话，则不用加)
CORE_TAP_REPO = "https://mirrors.aliyun.com/homebrew/homebrew-core.git".freeze
```

# 二、安装
```
/usr/bin/ruby brew_install
```

+ 如果卡住则更换源
```
git clone git://mirrors.ustc.edu.cn/homebrew-core.git/ /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core --depth=1

```

+ 执行更新操作，无报错则成功
```
brew update
```

# 三、替换源用于安装软件
## 1. 替换homebrew默认源
```
cd "$(brew --repo)"
git remote set-url origin https://mirrors.aliyun.com/homebrew/brew.git
```
## 2. 替换homebrew-core源
```
cd "$(brew --repo)/Library/Taps/homebrew/homebrew-core"
git remote set-url origin https://mirrors.aliyun.com/homebrew/brew.git
```

## 3. 设置 bintray镜像
#### 1、bash用户
```
echo 'export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.aliyun.com/homebrew/homebrew-bottles/' >> ~/.bash_profile
source ~/.bash_profile
```
#### 2、zsh用户
```
echo 'export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.aliyun.com/homebrew/homebrew-bottles/' >> ~/. zshrc
source ~/.zshrc
```

