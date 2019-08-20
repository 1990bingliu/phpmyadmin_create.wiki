# 如何上传超过8M的大文件？

php.ini 上传大文件主要涉及配置upload_max_filesize和post_max_size两个选项。

php.ini

```
...
file_uploads = On
upload_max_filesize = 64M
post_max_size = 64M
...
```
