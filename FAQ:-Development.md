
# FAQ: 开发环境

## Q1: 当前目录结构说明: 

- https://github.com/better-go/cookiecutter-go#generate-project-folder-structure
- 参考 `cookiecutter-go` 生成的目录结构解释.

## Q1: 新增微服务, 目录存放位置? 

- 用 goctl 生成api、rpc服务, 代码目录存放? 
- zeromall 当前目录是基于: https://github.com/better-go/cookiecutter-go 这个脚手架创建的. 
- 未使用 goctl, 部分原因是: 需要对工程目录, 做更多的定制化工作, goctl 不够.
- 言归正传: 新增子服务, 请放在: `zeromall/app/biz/` 目录下.
    - `zeromall/app/biz/xxx-micro-service-name-here`
    - https://github.com/zeromicro/zeromall/blob/main/app/biz/bill/cmd/main.go


- 公共基础服务集合: 

```
zeromall/app/basic/
```

- 业务服务集合: 

```
zeromall/app/biz/
```



