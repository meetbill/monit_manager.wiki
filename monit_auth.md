## monit 认证

可以通过 requests 和 urllib2 两种方式进行认证，这里推荐使用 urllib2 

urllib2.urlopen()函数不支持验证、cookie或者其它HTTP高级功能。要支持这些功能，必须使用build_opener()函数创建自定义Opener对象。

```
创建自定义 Opener 对象
authinfo = urllib2.HTTPBasicAuthHandler()
authinfo.add_password('monit',baseurl,username,password)
opener=urllib2.build_opener(authinfo)

安装 opener 对象作为 urlopen()使用的全局 opener
urllib2.install_opener(opener)

urllib2.urlopen(self.baseurl,timeout=5)
```
### requests

requests不是python自带的库，需要另外安装 easy_install or pip install,不建议使用
```
self.baseurl="http://127.0.0.1:2812"
self.auth = requests.auth.HTTPBasicAuth(username, password)
// 通过 respose.status_code 是否为 200 检测是否登陆成功 
response = requests.get(self.baseurl,auth=self.auth)

// 获取状态信息，xml 格式
url = self.baseurl + '/_status?format=xml'
response = requests.get(url, auth=self.auth)
```
