### Go Root
go root 是 golang 的基本库

### Go Path
go path 分为全局 path 和项目 path，是依赖包存放的文件路径。优先级是先加载项目 path 后加载全局 path。

### Go Mod
go mod 是 golang 常用的包管理工具，它提供了更加灵活的管理办法，可以对包进行版本控制。

常用的命令：
```shell
#在当前文件夹初始化一个新的 module，创建一个 go.mod 文件
go mod init
# 增加丢失的 module，去掉未用的 module（依赖导入优化）
go mod tidy
```

初始化 go mod 后，项目下会多出 go.mod 和 go.sum 文件

go.mod 为包管理软件

go.sum 为包的版本控制文件（构建状态跟踪文件）

### Go Proxy
由于地区原因，我们在下载外部依赖时往往需要代理服务器的支持。
1. 可以通过 ```go env```查看 golang 的环境变量。

2. 将 ```GO111MODULE``` 设置为 ```on``` 代表开启模块支持，只根据 Go Mod 下载依赖。

3. 将 ```GOPROXY``` 设置为 ```https://goproxy.io,direct``` 来开启代理。

