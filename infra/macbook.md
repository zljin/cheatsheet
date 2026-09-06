source  ~/.zprofile 



## DockerDesktop

qq邮箱 —> z19981998

```
本地安装 mysql、redis、rabbitmq

docker run -id --name dev-mysql -e MYSQL_ROOT_PASSWORD=123456 -p 3306:3306 mysql

docker run -id –-name dev-redis -p 6379:6379 redis

docker run -id -p 5672:5672 -p 15672:15672 --name dev-rabbitmq rabbitmq:management

http://localhost:15672/#/   # guest guest
```

## minikube

minikube start --driver=docker \
  --cpus=4 --memory=8192 \
  --docker-env HTTP_PROXY="http://host.docker.internal:7897" \
  --docker-env HTTPS_PROXY="http://host.docker.internal:7897" \
  --docker-env NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,host.docker.internal,host.minikube.internal"


minikube delete —purge


## macos

> 快捷键
ctrl+shift+G finder—>跳转到一个目录

### homebrew

> 快速安装软件

source  ~/.zprofile # 设置环境变量


安装jdk:

brew search zulu

brew install --cask zulu@8

/usr/libexec/java_home -V

brew list --cask | grep zulu

删除jdk25:
brew uninstall --cask zulu

安装maven:

清理.m2 未下载成功的包脚本
./cleanup.sh

brew install maven


查看安装的具体信息，如路径在哪:
brew --prefix maven

brew --cellar maven

brew info maven

```
软链接
/opt/homebrew/opt/maven

真正的路径在这
/opt/homebrew/Cellar/maven/3.9.11/libexec/conf
```

如何查看 cask安装的app的应用地址

brew info --cask zulu

brew list --versions # 查看安装了那些软件


问ai:
brew --cellar maven中cellar是干嘛的？
那为什么zulu不在cellar呢？

Iterm2 如何使用
https://juejin.cn/post/7267111166187012131