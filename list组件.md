### 设计规范
此组件是基于element-ui列表组件，此组件由表格组件、搜索组件、公共按钮组件和分页组件四个组件组成，并且可以根据配置任意组合。

##### 获取配置信息的接口

调用样例：getConfig()

返回样例：
``` javascript
{
  "type":"list",
  "fields":[
      {"name":"id", "field":"id", "type":"int", "primaryKey":true, "fastEdit":false},
      {"name":"姓名", "field":"username", "primaryKey":false, "fastEdit":true},
      {"name":"性别", "field":"sex", "type":"enum", "enum":{"1":"男","2":"女"}}
  ],
  "search" : [
      {"field":"username", "search":"like"},
      {"field":"sex"}
  ],
  "publicActions":[
      {"name":"添加", "action":"page", "url":"", "isDisabled":false}
  ],
  "itemActions":[
      {"name":"编辑", "action":"page", "url":"", "isDisabled":false},
      {"name":"删除", "action":"ajax", "url":"", "isDisabled":false, "confirm":true},
      {"name":"详情", "action":"page", "url":"", "isDisabled":false}
  ],
  "selectActions":{},
  "paging":{}
}
```

##### 获取列表数据的接口
调用样例：getList(search = array(), offset, length)

返回样例：

```javascript
[
  {"name":"名字1", "publishTime":"2017-12-12 00:11:11"},
  {"name":"名字2", "publishTime":"2017-12-12 00:11:11"}
]
```

##### 获取数据总数
调用样例：totalNum(search = array())

返回样例：

```javascript
129
```

##### 执行操作
调用样例：action(action, ids, data = array())

返回样例：

```javascript
true
```

