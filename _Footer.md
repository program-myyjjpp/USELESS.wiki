##  搭建步骤

***

### 1. 先搭建一个域名.
<img src="https://github.com/user-attachments/assets/14fdf584-34fb-47ce-93df-6ae4541954e6" width="800" />

```
php start.php start
```
### 2.程序包直接丢这个域名下面.
### 3.搭建域名的时候生成的数据库信息需要填写到`.env`里面.
```
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=
```
### 4.配置伪静态.
<img src="https://github.com/user-attachments/assets/774ead47-8450-44ad-8dc2-05735e9d12d8" width="800" />

```
location ^~ / {
  proxy_set_header Host $http_host;
  proxy_set_header X-Forwarded-For $remote_addr;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_http_version 1.1;
  proxy_set_header Connection "";
  if (!-f $request_filename){
      proxy_pass http://127.0.0.1:8788;
  }
}
location ~ \.php$ {
  return 404;
}
location ~ ^/\.well-known/ {
allow all;
}
location ~ /\. {
  return 404;
}
```
### 5.设置运行目录.
<img src="https://github.com/user-attachments/assets/b112dd77-8eed-4e89-b8a2-c77f3e59ad82" width="800" />

```
/public
```
### 6.TDK路径为 `/public/resource/tdk.txt`.
* 格式:
  ```
  顶级域名||标题||关键词1,关键词2,关键词3,关键词4||描述||备案号||logo标题
  ```
### 7.TDK配置无误即可运行接口 `get/api.exe`.


### 8.注意事项
* `.env`的`TEMPLATE_MAX_ID`参数为总的模板数量.
* 新增站点直接类似于泛站那种绑定域名即可.
* tdk那边的数据以 上什么域名就放什么域名为准, 上了站的域名tdk要清理.
* get以及post维持原样.
* 域名是否需要ssl自行决定,需要就自己手动申请证书即可.