# 快速上手

DaoCloud Service 2.0 支持用户编写应用部署脚本，并通过部署脚本，将制品部署在自有集群上。可以通过使用部署类库 dao-deploy 快速完成可用的部署脚本。

## 安装

> 2020 年 Python 2.7 将失去官方的维护支持，建议使用 Python 3 编写。

首先确保执行环境拥有 python3。

### 安装依赖

```bash
pip3 install requests six
```

### 安装 Dao-Deploy

```bash
pip3 install dao-deploy
```

## 编写

可以通过创建 `class::Deploy` 实例创建部署任务，该实例提供几个简单有用的装饰器来定义部署任务。

### before_deploy

`before_deploy` 装饰器用来注册部署准备任务，用来装饰需要在**部署任务执行前**执行的逻辑，该装饰器可以使用多次，部署前，会按照函数定义顺序依次执行。

### after_deploy

`after_deploy` 装饰器用来注册部署后续任务，用来装饰需要在**部署成功后执**行的逻辑，该装饰器可以使用多次，部署成功之后，会按照函数定义顺序依次执行。

### deploy_task

`deploy_task` 装饰器用来注册部署任务，**该装饰器只能注册一个函数**，如果有多个，将只有最后一个被注册，建议把部署逻辑写在使用该装饰器的函数里。

### check_deploy

`check_deploy` 该装饰器用来注册实例检查任务，会在部署任务执行完毕后执行，该函数**必须返回一个 bool 值**，该值是判断是否需要回滚的依据。

### rollback

`rollback` 该装饰器用来注册回滚任务，当部署被判断为部署失败的时候，会进行回滚。

> 所有的函数会被传入一个 `task_stone` 参数，可以在里面拿到必要的工具集，而且可以拿到前面逻辑的上下文，请在 《任务工具集》 查看更多使用方法。

## 示例

```python
import time
from dao_deploy import Deploy

d = Deploy()


@d.before_deploy
def do_something_before_deploy_0(task_stone):
    task_stone.logger.info("do something before deploy: task 0")
    time.sleep(1)


@d.before_deploy
def do_something_before_deploy_1(task_stone):
    task_stone.logger.info("do something before deploy: task 1")
    time.sleep(1)


@d.after_deploy
def do_something_after_deploy_0(task_stone):
    task_stone.logger.info("do something after deploy: task 0")
    time.sleep(1)


@d.after_deploy
def do_something_after_deploy_1(task_stone):
    task_stone.logger.info("do something after deploy: task 1")
    time.sleep(1)


@d.deploy_task
def do_deploy(task_stone):
    task_stone.logger.info("do deploy...")
    time.sleep(3)
    task_stone.logger.info("finish.")


@d.check_deploy
def check_deploy_is_success(task_stone):
    task_stone.logger.info("check instance...")
    time.sleep(1)
    task_stone.logger.info("deploy success!")
    return True


@d.rollback
def rollback_when_failed(task_stone):
    task_stone.logger.info("rollback...")


if __name__ == "__main__":
    d.run()
```