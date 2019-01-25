## monit 配置
### 全局配置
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
```
其中进程是否受监控信息会持久化在 `statefile` 中，程序重新启动后也会读取此文件，重启 monit 进程时如果不进行重新 monitor 对应进程，则是不会再守护对应进程(因重启多次失败后变为 unmonitor 状态的进程)的 