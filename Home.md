Welcome to the monit_manager wiki!

## 获取信息

### 获取信息流程
```
(1)获取xml信息
http://IP:2812/_status?format=xml
(2)通过xml转json工具转为json
```
### FAQ
为什么不直接http://IP:2812/_status?format=json获取json尼？
答：直接获取的json不符合使用要求，格式比较乱
