##  搭建步骤

## 1.TDK配置
* 路径:`admin.com/public/resource/tdk.txt`
* 格式:
  ```
  顶级域名||标题||关键词1,关键词2,关键词3,关键词4||描述||备案号||logo标题
  ```
* TDK注意事项:
> 1.关键词数量必须>=4,并且“,”分割(英文逗号).

> 2.备案号可以为空.

> 3.不支持双后缀域名.
## 2.搭建站点
<img width="500" alt="image" src="https://github.com/user-attachments/assets/f39eaaa2-9de0-447a-a088-29a5a2b6ee06" />

```
domain.com,www.domain,m.domain|1|0|0|82
```
* 这里就不多做解释了,自己看图片下面的文档.
## 3.配置/www/useless
* 需要搭建的域名放domain.txt(注意:放顶级域名).
* 上什么域名,就放什么域名.
* 跑了下面的api.py后,这个位置会生成一个数据库的映射`domain_db_map.txt`文档,这个文档拒绝做任何操作.
## 4.终端接口
* tdk配置无误即可终端运行接口( cert 为证书):
```
python3 /www/useless/api.py
```
```
python3 /www/useless/cert.py
```
#### 注意事项
* token的定义位置在`admin.com/.env`里面的`API_TOKEN`参数.
* 上多少域名就放多少域名的tdk,别什么我上100个站放1个tdk,意思准备剩下的99个站要每个站点去手动操作么.
* `admin.com/public/resource`为素材包,可以自定义,但是需要根据初始数据来模仿,比如什么符号间隔等等.
* 素材包是什么类型,前端就展现什么类型的站点.
* 跑证书脚本的时候,默认是当前服务器所有的域名.
##  3.get参数说明:
```
{
    "TOKEN": "token", //根目录.env的API_TOKEN值
    "PROXY_ADDR": "代理地址",
    "AUTH_KEY": "代理账号",
    "PASSWORD": "代理密码"
}
```
#### 注意事项
* 接口返回code 200说明正确,反之code 500说明有误.
* 需要跑接口的域名放domain.txt,要带http协议不要末尾的/.
##  4.post参数说明:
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
#### 注意事项
* 需要发布文章的域名放demo/domain.txt,要带http协议不要末尾的/.
* 关于文章处理,这边提供的是gpt生成文章,如果有自己的文章处理方式,也可以用自己的,但是文章要进行清洗,文件是utf-8,放入位置:demo/date