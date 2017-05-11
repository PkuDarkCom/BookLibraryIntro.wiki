#### 更新图书阅读状态
- 应用场景：用户点击收藏、阅读、已读图书调用该接口
- 接口地址：/book/updateReadStatus
- 请求示例

      http://localhost:8080/book/updateReadStatus?bookId=1&userId=1&operationType=2
- 请求参数

	<table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>图书ID</td><td>bookId</td><td>是</td><td>String</td><td>1</td><td></td></tr>
  <tr><td>用户ID</td><td>userId</td><td>是</td><td>String</td><td>1</td><td></td></tr>
<tr><td>操作状态</td><td>operationType</td><td>是</td><td>String</td><td>2</td><td>1:收藏(想读) 
  2:在读 
  3:已读</td></tr>
	</table>
- 返回结果
       <table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>返回码</td><td>code</td><td>是</td><td>int</td><td>1</td><td>

    1：操作成功(收藏/在读/已读)

    2：您已收藏该图书

    3：您已开始阅读该图书

    4：您已读完该图书
</td></tr>
  <tr><td>返回信息</td><td>msg</td><td>是</td><td>String</td><td>登录成功</td><td></td></tr>
  <tr><td>返回数据</td><td>data</td><td>否</td><td>String</td><td></td><td></td></tr>
       </table>

  示例如下<br>

    {"code":1,"msg":"更新成功","data":null}