## monit 配置

<!-- vim-markdown-toc GFM -->

* [1 monit 配置](#1-monit-配置)
    * [1.1 全局配置](#11-全局配置)
    * [1.2 监控进程](#12-监控进程)
        * [1.2.1 没有 PID 文件的进程咋办？](#121-没有-pid-文件的进程咋办)

<!-- vim-markdown-toc -->
## 1 monit 配置
### 1.1 全局配置
> * monithome_dir    # monit 主目录
> * monit_listenport # monit 监听端口
```
cat << EOF > ./conf/monitrc
set daemon  2
set logfile ${monithome_dir}/log/monit.log
set pidfile ${monithome_dir}/run/monit.pid
set idfile  ${monithome_dir}/run/monit.id
set statefile ${monithome_dir}/run/monit.state
set httpd port ${monit_listenport} and
    use address 0.0.0.0
    allow admin:monit
include ${monithome_dir}/conf/monit.d/*.conf
EOF

chmod 0700 ./conf/monitrc
```
> * 其中进程是否受监控信息会持久化在 `statefile` 中，程序重新启动后也会读取此文件
>   * 重启 monit 进程时如果不进行重新 monitor 对应进程，则是不会再守护对应进程（因重启多次失败后变为 unmonitor 状态的进程）
> * 配置文件的权限需要是 `0700`

### 1.2 监控进程

> * app_name # app 主目录
> * app_pid  # app pid 路径，必须是全路径,如 /var/run/xxx.pid
> * app_home # app 主目录
> * app_port # app 端口
```
cat << EOF > ./conf/monit.d/${app_name}.conf
check process ${app_name} with pidfile ${app_pid}
    start program = "${app_home}/app_control.sh start"
    stop program = "${app_home}/app_control.sh stop"
    if failed host 127.0.0.1 port ${app_port}  then restart
    if 3 restarts within 10 cycles then unmonitor
EOF
    chmod 0700 ./conf/monit.d/${app_name}.conf
```
进程类的监控以 check process abc 打头，其中 with pidfile 是指进程的 PID 记录在 /var/run/xxx.pid。monit 通过这个 pid 文件就可以明白，我们要求它监控那个进程了。
    
#### 1.2.1 没有 PID 文件的进程咋办？
这是个好问题，毕竟大多数的进程都是没有 PID 文件的。比如你的进程叫做 test_abc，是你通过./test_abc 叫起的进程，如何告诉 monit 我要监控这个进程。monit 提供了新的方法。MATCHING，就是进程 cmdline 匹配到了 test_abc，我就监控这个进程，监控项叫 test_abc
```
check process test_abc with MATCHING test_abc
      if changed pid then alert
```




