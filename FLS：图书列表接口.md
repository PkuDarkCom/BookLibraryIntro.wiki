#### 图书列表
- 应用场景
	图书列表
- 接口地址
	 /book/bookListData
- 请求示例
        
        查询全部：http://localhost:8080/book/bookListData

        条件查询：http://localhost:8080/book/bookListData?shelfType=01&searchContent=%E5%BF%85%E7%84%B6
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
- data数据字段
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

  返回示例<br>
   
      {"code":1,"msg":"查询成功","data":[{"summary":"\r\n\r\n《必然》的作者凯文·凯利，被称为“硅谷精神之父”和“世界互联网教父”。前两部《失控》和《科技想要什么》在中国出版后，引起巨大反响。书中凯文·凯利对十二种必然的科技力量加以详细的阐述，并描绘出未来三十年这些趋势如何形成合力指引我们前行的方向。\r\n\r\n作者凯文·凯利基于过往从业经历和对未来趋势的敏锐观察对十二个关键词“形成”“知化”“流动”“屏读”“使用”“共享”“过滤”“重混”“互动”“追踪”“提问”“开始”一进行了深入浅出的论断，并结合现实生活中种种生动的案例，给我们指明了科技新物种不断变迁的12条道路。它们每一个都是一种正在发生的趋势。同时，生活中的种种迹象也表明这些趋势将持续至少三十年。\r\n\r\n书中对未来的展望趣味十足，充满画面感，比如书中说道“未来，你的薪水高低将取决于你能否和机器人默契配合。90%的同事将会是看不到的机器，而没有它们，你的大部分工作将无法完成。”今天我们对未来充满无限期待，用天马行空的想象力描述它，但真正伟大的东西远远超出我们的想象。未来令人是难以置信的，但是，我们须相信那些不可能之事，我们尚处在开始的开始。在不远的将来，我们会向哪些方向前行，必然而然。\r\n\r\n——亚马逊编辑简单的华丽\r\n\r\n《必然》不是一本科技著作，也不单纯是一本思想著作，而是一个人倾尽心力为未来30年人类命运做的一次掐算。读过《失控》的人都知道，凯文·凯利说对了此前的30年。\r\n\r\n你愿意相信他所猜想的后30年吗？\r\n\r\n你的创业创新在不在未来的风口上？\r\n\r\n你的职业规划在不在未来的潮流中？\r\n\r\n你的行动会不会得到那个“新物种”的认可？\r\n\r\n吹一句牛——率先看到这本书的读者，就是比其他人领先完成一次思想升级。","image":"https://img1.doubanio.com/lpic/s29402699.jpg","author":"[美] 凯文·凯利","rating":"8.5","shelfName":"书房","bookId":"1","bookTitle":"必然","tags":" 未来   互联网   凯文凯利   趋势   人工智能 "}]}