### 安装mariadb
`sudo apt-get install mariadb`
### 检查服务是否启动
`systemctl status mysql.service`
### 查看mysql初始密码
`sudo vim /etc/mysql/debian.cnf`
### 修改密码
`use mysql;`   
`update user set authentication_string='***' where user='root';`  
`flush privileges;`  
`quit;`
### 授权访问
`GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION; `  
`flush privileges;`