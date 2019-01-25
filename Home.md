Welcome to the monit_manager wiki!

## monit 管理工具

> * [monit_config 配置说明](https://github.com/meetbill/monit_manager/wiki/monit_config)
> * [monit_cli 认证实现](https://github.com/meetbill/monit_manager/wiki/monit_auth)
> * [monit_cli 状态解析](https://github.com/meetbill/monit_manager/wiki/monit_status)
> * [monit_cli 异常日志](https://github.com/meetbill/monit_manager/wiki/monit_log)

### 获取信息流程
```
(1)获取xml信息
http://IP:2812/_status?format=xml
(2)通过xml转json工具转为json
```
### FAQ
为什么不直接http://IP:2812/_status?format=json获取json尼？
答：直接获取的json不符合使用要求，格式比较乱
