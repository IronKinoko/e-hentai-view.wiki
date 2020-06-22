**这里展示所有用到的的exhentai相关api**

## 相关说明

这是一段exhentai链接例子

`https://exhentai.org/g/1666878/d6cd3601ba/`

这是他的路由定义

`https://exhentai.org/g/:gid/:token/`

每一个详情页面都有对应的 `gid` 和 `token`， 后面调用接口的时候会用到

```http
https://exhentai.org
https://exhentai.org/api.php
```

## Gallery 相关接口

### 获取gallery详细信息
```javascript
url: https://exhentai.org/api.php
method: POST
content-type: application/json; charset=utf-8

body:{
  method: 'gdata',
  gidlist: [
      [gid, token]
    ]
}
```