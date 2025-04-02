# 要在沙盒中使用vnc技术，以便于宿主机可以访问沙盒内的图形界面程序（如：浏览器、命令行等），需要进行两步重要的操作。

***

## Dockerfile 
本项目提供了一个可以执行vnc监控以及使沙盒支持运行图形界面程序的dockerfile和启动脚本，我们可以在使用本项目代码构建沙盒之前，使用dockerfile在宿主机创建好自己的沙盒image：
```shell
docker build -t your_image_name:tag .
```

## 正确定义沙盒配置
使用带有vnc环境的image构建沙盒，在定义config对象的时候传入正确的参数（6080端口需要与沙盒初始化用到的start.sh脚本中的端口一致）：
```python
config = SandboxConfig(
            image_name="vnc_sandbox_test",
            image_tag="1.0",
            mem_limit="512m",
            network_disabled=False,  # 允许网络连接以便映射端口
            environment={"DEMO_ENV": "hello_world"},
            vnc_port=6080  # 设置VNC端口 这里是为了和dockerfile中定义的启动脚本中的vnc程序的端口保持一致，如果要修改这个端口 请保持脚本中的端口与config类的端口一致
        )
```
