##  搭建步骤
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
* TDK注意事项:
> 1.关键词数量必须>=4,并且“,”分割.

> 2.备案号可以为空.

> 3.不支持双后缀域名.
### 7.TDK配置无误即可运行接口 `get/app.exe`.
### 8.注意事项
* `.env`的`TEMPLATE_MAX_ID`参数为总的模板数量.
* `.env`的`API_TOKEN`参数为token值,可以自定义,但是get/post需要和这个值一样才能通过.
* 新增站点直接搭建的站点绑定域名即可.
* tdk那边的数据以 上什么域名就放什么域名为准, 上了站的域名tdk要清理.
* get以及post维持原样.
* 域名是否需要ssl自行决定,需要就自己手动申请证书即可.
##  get参数说明:
```
{
    "TOKEN": "token", //根目录.env的API_TOKEN值
    "PROXY_ADDR": "代理地址",
    "AUTH_KEY": "代理账号",
    "PASSWORD": "代理密码"
}
```
### 注意事项
* 接口返回code 200说明正确,反之code 500说明有误.
* 需要跑接口的域名放domain.txt,要带http协议不要末尾的/.
##  post参数说明:
```
{
    "MAX_ROUNDS":2, //每个域名需要发布的文章数量 自定义
    "sleep_time":5, //发布间隔时间,单位(秒)
    "API_TOKEN": "token", //根目录.env的API_TOKEN值
    "indexnow_key": "indexnow_token", //indexnow的token值,bing的推送
    "indexnow_hosts": ["@", "www", "m"], //域名解析段
    "indexnow_switch": "off", //off为关, on为开
    "schedule_time": "20:24", //发布时间定义,24H写法,到了这个时间才能发布(例子:比如当前时间是中午12:01,定义时间12:02 - 也就是到了02自动发布.)
    "PROXY_ADDR": "代理地址",
    "AUTH_KEY": "代理账号",
    "PASSWORD": "代理密码",
    "key_for_title": "title", //默认
    "key_for_content": "content", //默认
    "industries": {
        "demo": "demo/config.json" //默认
    }
}
```
### 注意事项
* 需要发布文章的域名放demo/domain.txt,要带http协议不要末尾的/.
* 关于文章处理,这边提供的是gpt生成文章,如果有自己的文章处理方式,也可以用自己的,但是文章要进行清洗,文件是utf-8,放入位置:demo/date