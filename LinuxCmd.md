# Linux 常用运维命令汇总

* netstat -s | egrep "listen|LISTEN" ：查看tcp的全连接队列溢出情况
* ss -lnt ： 查看tcp监听端口的全连接队列长度