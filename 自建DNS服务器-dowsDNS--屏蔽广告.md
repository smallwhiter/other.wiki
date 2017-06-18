1. 安装前准备  
```
apt-get install python -y  
apt-get update && apt-get install unzip -y  
```
2. 下载安装  
```
wget -N --no-check-certificate https://github.com/dowsnature/dowsDNS/archive/master.zip  
unzip master.zip  
mv dowsDNS-master dowsDNS
```  
3. 基础配置文件  
以下是dowsDNS的默认配置文件，可以根据需求来修改 上游DNS  
```
{
	"Remote_dns_server" : "114.114.114.114",
	 # 上游DNS，即一些dowsDNS没有指定的域名都由上游DNS解析，比如百度啥的。
 
	"Remote_dns_port":53,
	 # 上游DNS的端口，可以使用上游DNS为 208.67.222.222 搭配 5353 端口防DNS污染。
 
	"Rpz_json_path":"./data/rpz.json",
	"Local_dns_server" : "127.0.0.1",
	 # 监听IP，127.0.0.1 代表仅本地和局域网才能访问，设置 0.0.0.0 即可外网访问。
 
	"Local_dns_port" :  53,
	 # 监听端口，默认 53 ，可按需求修改，一般设备的DNS都只能设置 53 端口。
 
	"sni_proxy_on":false,
	 # SNI代理开关，当开启(true)这个设置后，DowsDNS所有的自定义设置的泛域名解析和hosts(包括自带的)都会强制指向下面 sni_proxy_ip 参数指定的 SNI代理IP。
 
	"Public_Server":false,
	 # 如果是局域网使用，写 false，如果是外网访问使用，写 true
 
	"sni_proxy_ip":"219.76.4.3"
	 # SNI代理 IP，如果你搭建或者有其他的SNI代理IP，可以放到这里使用。
}
```
修改配置文件的话，一般你只需要把 127.0.0.1 改成 0.0.0.0 即可，其他的不懂就多尝试或者不要动 。 
可以用 vim编辑器 手动修改，也可以用 sed 命令来修改。  
```
### vim编辑器打开配置文件修改，打开后按 I键 进入编辑模式，修改后按 ESC键 退出编辑模式，然后输入 :wq 保存并退出，输入 :q! 可以不保存强制退出。
vi config.json
 
### sed 直接替换修改
sed -i 's/127.0.0.1/0.0.0.0/g' config.json
```  

4. hosts配置文件(去广告)  
以下是dowsDNS的默认hosts配置文件，可以根据需求来修改/添加 hosts的地址，如果不懂请不要修改！

新版本中作者因为一些原因删除了屏蔽广告的hosts在线文件，所以失去了广告屏蔽功能，如果你想要这个功能，那么手动添加上即可。  
```
vim hosts_repository_config.json
```
添加  
```
"adaway":"https://raw.githubusercontent.com/aoccin/adaway/master/hosts"
```
示例配置文件（注意逗号）：
```
{
	"hosts":{
		"racaljk":"https://coding.net/u/scaffrey/p/hosts/git/raw/master/hosts",
		"adaway":"https://raw.githubusercontent.com/aoccin/adaway/master/hosts" # 这个是去广告用的
		#"xxx":"https://xxx.xxx/hosts" # 添加格式就是这样，需要注意的是 JSON格式最后一行不要逗号，注意上面三个默认配置的逗号。
	},
	"wrcd":"https://raw.githubusercontent.com/liuyunbin/dowsDNS/master/data/wrcd.json"
 
}
```
4. 自定义泛域名解析

当你想要对一些子域名/泛域名解析指定IP的时候，你可以修改 ~/dowsDNS/data/wrcd.json 文件
```
cd ..
cd data
```
打开后会看到大概如下(可能会变动)格式：  
```
{
"gvt0.com":"219.76.4.4", 
"*.gvt0.com":"219.76.4.4", 
"gvt1.com":"219.76.4.4", 
"*.gvt1.com":"219.76.4.4", 
"gvt2.com":"219.76.4.4",
"*.gvt2.com":"219.76.4.4",
"gvt3.com":"219.76.4.4",
"*.gvt3.com":"219.76.4.4",
"youtube.com":"219.76.4.4", 
"*.youtube.com":"219.76.4.4", 
"ytimg.com":"219.76.4.4",
"*.ytimg.com":"219.76.4.4",
"youtu.be":"219.76.4.4",
"*.youtu.be":"219.76.4.4",
"googlevideo.com":"219.76.4.4",
"*.googlevideo.com":"219.76.4.4",
"ggpht.com":"219.76.4.4",
"*.ggpht.com":"219.76.4.4"
}
```
假如你要给基于谷歌域名 google.com 的所有二级域名做泛域名解析，那么直接这样写：

这代表， www.google.com xxx.google.com 233.google.com 等任何基于 google.com 的域名都是解析为 1.1.1.1 这个IP。  

> 注意：JSON格式的文件，最后一行不能有 , 逗号，注意看上面文件的 逗号格式！格式错误会导致无法启动。

```
"*.google.com":"1.1.1.1",
```
但是上面的那个智能解析 xxx.google.com 这样的二级域名，不包括 顶级域名本身 google.com ，所以你可能需要把这个也给加上，同样这也是子域名的添加方法。
```
"google.com":"1.1.1.1",
```

- 使用说明

```
# 首先我们进入 dowsDNS的目录
cd /root/dowsDNS
 
# 调试运行
python start.py
# 调试运行是前台运行，关闭SSH后就会断开，要后台运行请看下面的命令。调试运行按 Ctrl+C键 退出。
 
# 带日志运行
nohup python start.py > /tmp/dns.log 2>&1 &
# 当DNS请求很多的时候，日志就会很大，所以建议调试的时候用日志看看即可，平时建议不带日志运行！
 
# 不带日志运行
nohup python start.py > /dev/null 2>&1 &
# 停止 dowsDNS
kill -9 $(ps -ef|grep "python start.py"|grep -v grep|awk '{print $2}')
 
# 查看日志（如果带日志运行）
tail -f /tmp/dns.log
```
日志基本长这样：
```
INFO:root:Query:	www.google-analytics.com.
INFO:root:Query:	clients5.google.com.
INFO:root:Revise:	clients5.google.com.
INFO:root:Query:	lh3.googleusercontent.com.
INFO:root:Revise:	lh3.googleusercontent.com.
INFO:root:Query:	apis.google.com.
INFO:root:Revise:	apis.google.com.
INFO:root:Query:	notifications.google.com.
INFO:root:Revise:	notifications.google.com.
```
- 运行无报错，但DNS解析没反应

防火墙的问题
```
iptables -I INPUT -m state --state NEW -m tcp -p udp --dport 本地监听DNS端口 -j ACCEPT
 
# 删除防火墙规则，内容一样把 -I 换成 -D 就行了：
iptables -D INPUT -m state --state NEW -m tcp -p udp --dport 本地监听DNS端口 -j ACCEPT
```
- 升级 dowsDNS

```
cd /root/dowsDNS
# 进入dowsDNS目录（如果安装目录不一样请自行替换）
 
python update.py
```

> 来自：https://doub.bid/dowsdns-jc2/