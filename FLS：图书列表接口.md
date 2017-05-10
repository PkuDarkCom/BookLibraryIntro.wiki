#### 图书列表
- 应用场景

	图书列表
- 接口地址

	 /book/bookList
- 请求参数

	<table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>书架类型</td><td>shelfType</td><td>否</td><td>String</td><td>01</td><td></td></tr>
  <tr><td>搜索内容</td><td>searchContent</td><td>否</td><td>String</td><td>必然</td><td>可输入ISBN/书名/作者</td></tr>
	</table>
- 返回结果
       <table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>返回码</td><td>code</td><td>是</td><td>int</td><td>1</td><td></td></tr>
  <tr><td>返回信息</td><td>msg</td><td>是</td><td>String</td><td>查询成功</td><td></td></tr>
  <tr><td>返回数据</td><td>data</td><td>否</td><td>String</td><td></td><td>见下方</td></tr>
       </table>
  data数据字段
      <table>
<tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
<tr><td>图书ID</td><td>bookId</td><td>是</td><td>String</td><td>1</td><td></td></tr>
  <tr><td>封面图</td><td>image</td><td>是</td><td>String</td><td>https://img1.doubanio.com/lpic/s29402699.jpg</td><td></td></tr>
  <tr><td>作者</td><td>author</td><td>是</td><td>String</td><td>[美] 凯文·凯利</td><td></td></tr>
  <tr><td>豆瓣评分</td><td>rating</td><td>是</td><td>String</td><td>8.5</td><td></td></tr>
  <tr><td>书架名称</td><td>shelfName</td><td>是</td><td>String</td><td>书房</td><td></td></tr>
  <tr><td>图书标题</td><td>bookTitle</td><td>是</td><td>String</td><td>必然</td><td></td></tr>
  <tr><td>标签</td><td>tags</td><td>是</td><td>String</td><td>未来   互联网   凯文凯利   趋势   人工智能</td><td></td></tr>
       </table>

  示例如下<br>
  {"code":1,"msg":"查询成功","data":"[{\"image\":\"https://img1.doubanio.com/lpic/s29402699.jpg\",\"author\":\"[美] 凯文·凯利\",\"rating\":\"8.5\",\"bookId\":\"1\",\"shelfName\":\"书房\",\"bookTitle\":\"必然\",\"tags\":\" 未来   互联网   凯文凯利   趋势   人工智能 \"}]"}