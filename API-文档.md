## API 说明
本 API 为《纯正商业级应用-微信小程序开发实战》课程提供数据

无论是提交数据还是返回数据只支持 json ,不支持 xml

所有 API 均支持跨域，目前不做任何限制，后期根据情况可能会限制跨域访问  

API 遵从严格的 HTTP 动作并采用标准的 Http Status Code 作为响应状态， 建议采用 HTTP 状态码作为 Api 调用是否成功的标识,具体异常请通过错误码判断。  

API 支持 HTTPS，在开发小程序时，请在小程序项目设置中勾选“不校验HTTPS证书”

## 期刊
### 获取最新一期
##### 请求URL
` /blink/journal/latest`
  
##### 请求方式
GET 

##### 返回示例 

``` 
 {
  "success": true,
  "code": 20000,
  "message": "成功",
  "data": {
    "latest": {
      "id": "1233",
      "title": "李安<<饮食男女>>",
      "content": "人生不能像做菜，把所有的料准备好才下锅",
      "imageUrl": "http://127.0.0.1:5000/images/movie.7.png",
      "issue": 8,
      "favoriteNum": 11,
      "likeStatus": 0,
      "publishDate": "2020-10-17 10:30:31",
      "type": 100
    }
  }
}
```

##### 返回参数说明 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|id |Long   |期刊 id  |
|title|String|标题|
|content|String|期刊内容|
|imageUrl|String|期刊封面图片链接|
|issue|Integer|期号|
|favoriteNum|Integet|点赞人数|
|likeStatus|Integer|1 已点赞 0 未点赞|
|publishDate|Date|出版日期|
|type|Integer|期刊类型<br/> 100 电影 200 音乐 300 句子|