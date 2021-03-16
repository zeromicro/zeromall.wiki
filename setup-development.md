

# development: 

- 搭建本地开发环境: 


## 准备工作: 

- go 开发环境: 安装/配置
- docker 环境搭建: 安装
- protobuf 安装: 安装

### go 安装: 

- https://golang.org/dl/

```
brew install go
```

### docker: 

- https://docs.docker.com/engine/install/


### protobuf: 

- https://github.com/zeromicro/zeromall/blob/main/Makefile.install.mk#L4


```
	go get -u -v github.com/gogo/protobuf/protoc-gen-gofast
	go get -u -v github.com/gogo/protobuf/proto
	go get -u -v github.com/gogo/protobuf/jsonpb
	go get -u -v github.com/gogo/protobuf/protoc-gen-gogo
	go get -u -v github.com/gogo/protobuf/gogoproto
```

## 启动中间件: 

### etcd: 

- 用于 rpc 服务的服务发现
- https://github.com/zeromicro/zeromall/blob/main/deploy/local/infra-kv-etcd.sh
- 启动 docker 容器: 

```

```




### mysql: 

- 启动 docker 容器:



### rabbitmq: 

- 消息队列, 启动 docker 容器: 
- https://github.com/zeromicro/zeromall/blob/main/deploy/local/infra-mq-rabbitmq.yml#L12

```

```


## 单个业务 - 子服务启动顺序: 

- 以 queue 服务为例:  `app/basic/queue/cmd/main.go`
- 服务启动顺序: 
    - [x] `inner server`: 内部 rpc 服务(grpc)
    - [x] `outer server`: 对外 http api 服务
    - [x] `admin server`: 对内 admin http api 服务
    - [x] `job server`: 对内 job 服务(异步/定时任务)


### rpc server: 

- 先启动:
- 需要预先启动 `etcd` docker 容器, 用于服务发现.
- 其他3个服务, 默认可能会依赖 rpc server(inner) 启动. 

### api server: 

- 

### admin server: 

- 

### job server: 

- 




