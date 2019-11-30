
# 1）解决最大打开文件数问题：
<br>如果程序提示“Too many open files”错误时，可能是限制最大打开文件数，可以执行以下命令查看当前用户允许最大打开文件数：
<br>ulimit -a
<br>
<br>列表中以下项为最大打开文件数：
<br>open files                      (-n) 1024      #指单个进程最大打开文件数
<br>
<br>使用命令: lsof -p <pid>      可以查看单个进程所有打开的文件详情
<br>例：lsof -p 3092 | wc -l
<br>
<br>
<br>增加允许打开的文件数：修改系统配置文件
<br>sudo vim /etc/security/limits.conf
<br>
<br>#在最后加入
<br>root soft nofile 65535
<br>root hard nofile 65535
<br>* soft nofile 65535
<br>* hard nofile 65535
<br>
<br>保存后，重新打开终端即可生效。
<br>注：ubuntu下的非root用户的终端最大支持4096（而非root用户在SSH终端可以支持65535），而root用户下可以设置到65535。
<br>
<br>
<br>
# 2）解决地址重用问题：
<br>如果程序出现“Cannot assign requested address”错误信息，可以看看/etc/sysctl.conf文件是否添加了相关设置。
<br>
<br>#修改以下文件：
<br>sudo vim /etc/sysctl.conf
<br>
<br>#文件中加入
<br>net.ipv4.tcp_fin_timeout=30
<br>net.ipv4.tcp_timestamps=1
<br>net.ipv4.tcp_tw_reuse=1
<br>net.ipv4.ip_local_port_range=1000 65000

<br>#持久化
<br>sysctl -p
<br>
<br>#重新打开终端（如果还出现错误，则重启系统试试）
<br>
<br>#统计TCP数：
<br>netstat -n | awk '/^tcp/ {++state[$NF]} END {for(a in state) print a, state[a]}'
<br>ss -ant | awk 'NR>=2 {++State[$1]} END {for (key in State) print key,State[key]}'
<br>ss -s
<br>
<br>
<br>
<br>
# 3) 压力测试方法：
<br>说明：由于ubuntu的终端下非root用户只能支持最大4096个文件打开，所以需要在root用户下做压力测试，以下为root用户下做压力测试。
<br>注：通过su命令进入root用户
<br>
<br>
<br>#创建压力测试目录及配置文件
<br>创建一个目录，在该目录下创建两个配置文件，在文件中添加以下配置参数：
<br>例：在home目录下创建stresstest目录，如：/home/stresstest
<br>
<br>配置文件：bigdnseed.conf
<br>allowalladdr=1
<br>trustaddress=127.0.0.1:9901
<br>
<br>stressbacktest=1
<br>backtestaddrcount=1500
<br>
<br>showrunstatdata=1
<br>showrunstattime=1
<br>
<br>showdbstatdata=0
<br>showdbstattime=10
<br>
<br>
<br>配置文件：dnseedstresstest.conf
<br>localip=127.0.0.1
<br>trustport=9901
<br>beginport=10000
<br>portcount=5000
<br>perportcount=16
<br>connectip=127.0.0.1  #::1
<br>connectport=9906
<br>perconnectcount=1500
<br>maxconnectcount=2000000
<br>
<br>
<br>注：配置参数说明请参见HELP，例：bigdnseed -help
<br>
<br>
<br>
<br>#运行程序
<br>
<br>#运行bigdnseed主程序：
<br>bigdnseed -workdir=/home/stresstest
<br>
<br>#运行压力测试程序
<br>bigdnseed_test -workdir=/home/stresstest
<br>
<br>
<br>
<br>#运行统计说明
<br>
<br>#bigdnseed程序统计说明：
<br>2019-02-22 16:57:18 [INFO] <STAT> Session:8459 {In:4195 Out:4264}, Total: {In:1386009-1460 (S:1386008-1460 F:1-0), Out:1378732-1359 (S:1378732-1359 F:0-0)}
<br>
<br>Session: 当前TCP会话数
<br>In: 当前TCP接收会话数
<br>Out: 当前TCP回访会话数
<br>Total: 累计统计数
<br>In: 累计接收会话数 - 每秒计数
<br>S: 累计接收会话成功数 - 每秒计数
<br>F: 累计接收会话失败数 - 每秒计数
<br>Out: 累计回访会话数 - 每秒计数
<br>S: 累计回访会话成功数 - 每秒计数
<br>F: 累计回访会话失败数 - 每秒计数
<br>
<br>
<br>#bigdnseed_test程序统计说明：
<br>2019-02-22 16:57:12 [INFO] <STAT> ======================================================
<br>2019-02-22 16:57:12 [INFO] <STAT> Current connect count: 9104
<br>2019-02-22 16:57:12 [INFO] <STAT> Current in count: 4560
<br>2019-02-22 16:57:12 [INFO] <STAT> Current out count: 4544
<br>2019-02-22 16:57:12 [INFO] <STAT> Total out count: 1380122 - 1502
<br>2019-02-22 16:57:12 [INFO] <STAT> Out success: 1380122 - 1502
<br>2019-02-22 16:57:12 [INFO] <STAT> Out fail: 0 - 0
<br>2019-02-22 16:57:12 [INFO] <STAT> Total in count: 1372938 - 1500
<br>
<br>Current connect count: 当前TCP连接数
<br>Current in count: 当前接收连接数
<br>Current out count: 当前出连接数
<br>Total out count: 累计出连接数
<br>Out success: 累计出连接成功数
<br>Out fail: 累计出连接失败数
<br>Total in count: 累计接收连接数
<br>
<br>
