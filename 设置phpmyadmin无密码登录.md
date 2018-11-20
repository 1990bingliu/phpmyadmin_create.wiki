# 如何设置无phpmyadmin无密码登录
phpmyadmin连接mysql数据库，出于安全考虑，默认不允许使用空密码连接数据库。因为数据库一般都设置密码访问。

# 配置方法
phpmyadmin安装目录下的 libraries/config.default.php 文件，找到对应的配置，按下面的值进行修改即可。
```
// MySQL user
$cfg['Servers'][$i]['user'] = 'root';

// MySQL password
$cfg['Servers'][$i]['password'] = '';

// Whether to try to connect without password
$cfg['Servers'][$i]['nopassword'] = true;

// whether to allow login of any user without a password
$cfg['Servers'][$i]['AllowNoPassword'] = true; 
--------------------- 
作者：傲雪星枫 
来源：CSDN 
原文：https://blog.csdn.net/fdipzone/article/details/50901024 
版权声明：本文为博主原创文章，转载请附上博文链接！
```