## monit 认证

可以通过 requests 和 urllib2 两种方式进行认证，这里推荐使用 urllib2 

### requests

requests不是python自带的库，需要另外安装 easy_install or pip install,不建议使用
```
self.baseurl="http://127.0.0.1:2812"
self.auth = requests.auth.HTTPBasicAuth(username, password)
r = requests.get(self.baseurl,auth=self.auth)
```
