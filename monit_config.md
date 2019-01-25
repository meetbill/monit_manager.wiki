## monit 配置
配置变量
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