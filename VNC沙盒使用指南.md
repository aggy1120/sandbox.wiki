# 要在沙盒中使用vnc技术，以便于宿主机可以访问沙盒内的图形界面程序（如：浏览器、命令行等），需要进行两步重要的操作。

***

## Dockerfile以及start.sh脚本准备 
本项目提供了一个可以执行vnc监控以及使沙盒支持运行图形界面程序的dockerfile和启动脚本，我们可以在使用本项目代码构建沙盒之前，使用dockerfile在宿主机创建好自己的沙盒image，并在沙盒创建成功后，通过sandbox的文件上传接口把vnc环境的启动脚本传入沙盒再执行一下脚本，启动vnc程序：
```shell
docker build -t your_image_name:tag .
```
```python
 # 启动带端口映射的沙盒
        print("\n6. 创建带端口映射的沙盒实例")
        host_port = find_free_port()
        session_id = "demo_session_2"
        print(f"创建沙盒: session_id={session_id}, 映射VNC端口到宿主机端口 {host_port}")
        sandbox2 = None
        try:
            sandbox2 = factory.run(session_id, host_port=host_port)
            if sandbox2:
                print(f"沙盒创建成功: container_id={sandbox2.container_id}, VNC端口映射: 6080 -> {host_port}")
                
                # 上传并执行 start.sh 脚本
                start_script_path = os.path.join(os.path.dirname(os.path.dirname(__file__)), "start.sh")
                if os.path.exists(start_script_path):
                    print(f"\n上传并执行 start.sh 脚本")
                    if sandbox2.upload_file(start_script_path, "/tmp"):
                        print("start.sh 上传成功")
                        # 添加执行权限并运行脚本
                        process = sandbox2.exec(["chmod", "+x", "/tmp/start.sh"])
                        process.wait()
                        process = sandbox2.exec(["/tmp/start.sh"])
                        for line in process.stdout:
                            print(f"脚本输出: {line}", end='')
                        return_code = process.wait()
                        print(f"脚本执行完成，退出码: {return_code}")
                    else:
                        print("start.sh 上传失败")
                else:
                    print(f"start.sh 脚本不存在: {start_script_path}")
            else:
                print("沙盒创建失败")
        except Exception as e:
            print(f"创建沙盒出错: {str(e)}")
            print(f"错误详情: {traceback.format_exc()}")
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
            vnc_port=6080  # 设置VNC端口
        )
```
