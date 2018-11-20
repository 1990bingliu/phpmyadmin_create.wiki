# 如何修改phpmyadmin的默认连接mysql的端口号
phpmyadmin安装目录下的 libraries/config.default.php 文件

# 修改参数如下:
```
$cfg['Servers'][$i]['port'] = '3307';
```