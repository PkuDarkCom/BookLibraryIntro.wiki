#### 用户登录
- 应用场景：用户登录
- 接口地址：/login/checkLogin
- 请求示例：http://localhost:8080/login/checkLogin?loginName=admin&loginPwd=123456
- 请求参数

	<table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>登录名</td><td>loginName</td><td>是</td><td>String</td><td>admin</td><td>可输入用户名/手机号</td></tr>
  <tr><td>密码</td><td>loginPwd</td><td>是</td><td>String</td><td>123456</td><td>用户密码</td></tr>
	</table>
- 返回结果
       <table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>返回码</td><td>code</td><td>是</td><td>int</td><td>1</td><td>

   1：登录成功

   2：用户名错误 

   3：密码错误

   4：用户已注销  </td></tr>
  <tr><td>返回信息</td><td>msg</td><td>是</td><td>String</td><td>登录成功</td><td></td></tr>
  <tr><td>返回数据</td><td>data</td><td>否</td><td>String</td><td></td><td>见下方</td></tr>
       </table>
  data数据字段
      <table>
  <tr><th>字段名</th><th>变量名</th><th>必填</th><th>类型</th><th>示例值</th><th>描述</th></tr>
  <tr><td>用户名</td><td>loginName</td><td>是</td><td>String</td><td>admin</td><td>用户名</td></tr>
  <tr><td>用户手机号</td><td>phoneNo</td><td>是</td><td>String</td><td>18888888888</td><td>手机号</td></tr>
       </table>

  示例如下<br>

         {"code":1,"msg":"登录成功","data":{"userName":"admin","phoneNo":"18888888888"}}