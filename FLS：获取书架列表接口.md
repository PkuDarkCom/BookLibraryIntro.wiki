#### 书架列表
- 应用场景：书架列表
- 接口地址：/book/bookShelfList
- 请求示例
        
        http://localhost:8080/book/bookShelfList
- 请求参数

	<table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
	</table>
- 返回结果
       <table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>返回码</td><td>code</td><td>是</td><td>int</td><td>1</td><td></td></tr>
  <tr><td>返回信息</td><td>msg</td><td>是</td><td>String</td><td>查询成功</td><td></td></tr>
  <tr><td>返回数据</td><td>data</td><td>否</td><td>String</td><td></td><td>见下方</td></tr>
       </table>
- data数据字段
      <table>
<tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
<tr><td>书架类型</td><td>shelfType</td><td>是</td><td>String</td><td>01</td><td></td></tr>
  <tr><td>书架名称</td><td>shelfName</td><td>是</td><td>String</td><td>书房</td><td></td></tr>
       </table>

  返回示例<br>
   
      {"code":1,"msg":"查询成功","data":[{"shelfType":"01","shelfName":"书房"},{"shelfType":"02","shelfName":"客厅"},{"shelfType":"03","shelfName":"卧室"}]}