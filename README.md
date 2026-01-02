云崽安装早柚核心

一步步写的，绝对详细



首先预备 trss yunzai 或者 miao-yunzai

然后安装 https://github.com/XasYer/ws-plugin



用 docker 安装早柚核心，命令自己看下 https://docs.sayu-bot.com/Started/DockerCore.html 会有最新的

```shell
docker run -d \
  --name gsuid_core \
  --restart unless-stopped \
  -p 8765:8765 \
  -v /opt/gscore_data:/gsuid_core/data \
  -v /opt/gscore_plugins:/gsuid_core/gsuid_core/plugins \
  -v gsuid_core_venv:/venv \
  docker.cnb.cool/gscore-mirror/gsuid_core:latest
```



**自己电脑**打开 powershell 输入 ssh -L 8765:localhost:8765 root@你的服务器 IP

输入密码（输入过程不可见）

powershell 放在后台别关

浏览器打开 http://127.0.0.1:8765/genshinuid 就能看到管理面板了

账号 root 密码 root



**先改 web 密码**

User Authentication -> User

把 test 用户禁用

root 修改密码



左侧栏 `core 配置`，找到 `masters`，写上自己 QQ 号，确认修改



对着机器人发送

`#ws 添加连接`

`gscore,3`

`ws://127.0.0.1:8765/ws/yunzai,5,0,`



`docker logs -f --tail 200 gsuid_core` 可以看日志

看到连接成功就行



对着机器人发送

`core 安装插件 GenshinUID`

`core 重启`

`gs 帮助`



结束
