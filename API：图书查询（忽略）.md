#### 获取书籍信息
- 应用场景

	比如：展示某一书架上所有图书，展示标题有“花”的图书，展示作者为“ABC”的图书
- 接口连接

	`GET` Domain/v1/Book/Search/<br>
- 请求参数

	<table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>13位ISBN代码</td><td>isbn13</td><td>否</td><td>Int</td><td>9787115423054</td><td>该书籍的13位ISBN代码</td></tr>
  <tr><td>书籍标题</td><td>title</td><td>否</td><td>String</td><td>小王子</td><td>书籍的标题或者部分标题</td></tr>
  <tr><td>原始标题</td><td>origin_title</td><td>否</td><td>String</td><td>小王子</td><td>书籍原始标题或者部分原始标题</td></tr>
  <tr><td>作者</td><td>author</td><td>否</td><td>String</td><td>小明</td><td>作者名字</td></tr>
  <tr><td>译者</td><td>translator</td><td>否</td><td>String</td><td>Xiao Ming</td><td>译者名字</td></tr>
  <tr><td>出版社</td><td>publisher</td><td>否</td><td>String</td><td>中国友谊出版公司</td><td>出版社名字</td></tr>
  <tr><td>TAG</td><td>tags</td><td>否</td><td>String</td><td>言情小说</td><td>TAG</td></tr>
  <tr><td>阅读状态</td><td>is_read</td><td>否</td><td>String</td><td>ture</td><td>阅读状态</td></tr>
  <tr><td>电子书</td><td>is_ebook</td><td>否</td><td>String</td><td>false</td><td>是否是电子书</td></tr>

	</table>

- 举例如下<br>
         通过ISBN查询书籍:<br>
	`Domain/v1/Book/Search/?isbn13=9787115423054`<br>
         通过标题查询:<br>
	`Domain/v1/Book/Search/?title=abc`<br>
         多条件查询:<br>
	`Domain/v1/Book/Search/?title=abc&tags=sf`<br>


- 返回结果
