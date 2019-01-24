## monit_cli 异常日志
<!-- vim-markdown-toc GFM -->

* [monit 未运行(111)](#monit-未运行111)
* [monit 运行中，但拒绝连接(104)](#monit-运行中但拒绝连接104)

<!-- vim-markdown-toc -->

### monit 未运行(111)
```
ERROR: 01-25 03:18:44: monit_cli.py:59 * 64 [url]:http://xx.xx.xx.xx:2812/_status?format=xml [error]:<type 'exceptions.Exception'> [e]:<urlopen error [Errno 111] Connection refused>
```
### monit 运行中，但拒绝连接(104)
```
ERROR: 01-25 03:18:44: monit_cli.py:59 * 64 [url]:http://xx.xx.xx.xx:2812/_status?format=xml [error]:<type 'exceptions.Exception'> [e]:[Errno 104] Connection reset by peer
```
