### 部署环境
## 1. nginx、tomcat、maven
nginx 添加access.log 、 error.log 、nginx.pid
tomcat注意shutdown端口不要重复
maven 配置/etc/profile 的环境变量
## 2. ulimit查看文件打开数 
ulimit -a 修改 /etc/security/limits.conf 
*                -       nofile          65535
root             -       nofile          65535