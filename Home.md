Welcome to the samba wiki!
​Samba安装方式：YUM安装
一、实验环境：
客户端：Windows  访问samba服务器

Samba服务器（文件共享）：centos 7 



确保实验环境的网络连通。

二、实验案例
匿名访问

用户认证

三、安装过程
1、安装：rpm包、yum安装



#yum源

#yum repolis  查看yum源

#yum install samba -y

2、启动



#systemctl start smb  

#systemctl status smb

#systemctl enable smb 开机启动

注意：

启动后测试：如访问不通，

查看防火墙状态

[root@localhost ~]# firewall-cmd  --state

running

[root@localhost ~]# systemctl stop firewalld

[root@localhost ~]# firewall-cmd  --state

not running

[root@localhost ~]#

临时关闭安全访问控制系统

[root@localhost samba]# setenforce 1

[root@localhost samba]# setenforce 0





开启匿名访问模式：

[global]添加

        workgroup = SAMBA

        security = user

        map to guest = Bad User

        passdb backend = tdbsam

        printing = cups

        printcap name = cups

        load printers = yes

        cups options = raw



建立共享区块



       path  = XXX'   一定要先创建文件夹，而且赋予权限chmod -R 777             /opt/share219/否则报错



	public   = yes   是否允许匿名访问

	writable = yes   让文件可写



 账户访问

1、创建本地用户

 useradd  pig

[root@localhost samba]# passwd pig

2、将本地用户创建为samba用户

pdbedit -a /smbpasswd -a pig

3、列出smb用户

[root@localhost ~]# pdbedit -L

4、共享块设置

homes共享块默认打开，创建完用户后，可访问家目录。

[homes]

        comment = Home Directories

        valid users = %S, %D%w%S

        browseable = No

        read only = No

        inherit acls = Yes

注意：家目录访问，如果不想开放用户家目录的访问，可以去掉homes共享块

客户需求：用户访问各自家目录，public公共区块除了某个用户可以写，其他users read only!

[public]

        comment = public

        path = /home/public

        public = yes

        write list = pig



Last 最后重点

如果访问异常再次检查!!!



1、防火墙firewalld 

2、linux 安全访问控 setenforce 0

3、重新启动smb服务

[root@localhost samba]# systemctl stop smb

[root@localhost samba]# systemctl start smb

4、清除客户端缓存： net use *  /delete

5、文件夹是权限是否正确

   chmod -R 777 /opt/share219/



