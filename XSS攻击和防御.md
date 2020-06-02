第一章 概述
在客户端与服务端进行交互时，输入输出是最为常见的特征。比如：数据查询、表单提交。而针对于该场景最经常出现的安全漏洞为：XSS攻击与SQL注入。

从输入输出的层面看，XSS攻击与SQL注入都属于输入时未进行安全编码而导致在输出时产生漏洞。但细分到漏洞的触发和代码安全则又存在差异，本期讲解XSS攻防对抗。

第二章 XSS攻击
2.1.   XSS攻击概述
所有XSS攻击一定伴随着用户的输入与输出，即用户的输入在某处进行输出，如果程序未对用户的输入或者输出时进行有效编码、过滤，亦或者编码及过滤方式被绕过，导致程序某处输出可由客户端输入所控制，由此可在输入处构造在输出处可执行的javascript代码，即产生XSS攻击。

2.2.   XSS攻击危害
通常安全工程师为证明XSS漏洞存在会采用弹窗的方式，但这绝对并不是XSS所带来的危害。

在实际攻击中，攻击者可通过XSS攻击盗取用户cookie、JWT、钓鱼攻击等。在允许跨域的前提下将放大XSS攻击，如利用ajax技术实现XSS蠕虫。

2.3.   XSS攻击类型
XSS攻击根据触发情形分为4种类型，分别为反射型、存储型、DOM型、Flash型。

2.3.1.    反射型XSS攻击
应用程序对用户的输入经过一定的处理进行输出，但并未将此输入存入数据库。如果此时在输入或输出时为进行有效编码处理，将导致反射型XSS攻击。

在如下场景中较易产生该类漏洞：

* 搜索将关键字返回;

* 注册、登录将用户名返回;

* jsonp请求callback函数名;

* 错误提示返回用户提交字段;

……

2.3.2.    存储型XSS攻击
应用程序对用户的输入经过一定的处理保存在数据库中，然后提供给其他页面进行取值输出，输入和输出有可能并不在同一页面，如果在入库或出库时为均未进行有效编码处理，将导致存储型XSS攻击。

在如下场景中较易产生该类漏洞：

* 留言;

* 站内信;

* Blog评论;

* 个人信息;

* 表单提交(表格数据、描述等);

……

2.3.3.    DOM型XSS攻击
DOM型XSS攻击除了具备反射型XSS攻击所伴随的输入输出外，在输出页面的JavaScript会对输出进行处理，此时如果JavaScript对输出处理不当，将可通过输入构造可执行的js，导致DOM型XSS攻击。

DOM型XSS与反射型XSS最大区别在于，DOM型XSS并不会将客户端输入经过服务端处理，而是在js逻辑中处理。

在如下场景中较易产生该类漏洞：

* js渲染前端效果(高亮显示);

* js引导跳转;

* 从URL中取值并嵌入js逻辑;

……

2.3.4.    Flash型XSS攻击
FLASH文件中的ActionScript函数ExternalInterface.call()可与宿主页面的javascript通信，执行代码范式为：ExternalInterface.call("调用js函数名","js函数的参数")。ActionScript将js函数的参数存放在root.loaderInfo.parameters对象里，如果ActionScript中ExternalInterface.call()接受参数值如果可控，将导致flash型XSS攻击。

在如下场景中较易产生该类漏洞：

* 上传flash控件;

* 播放flash控件;

* Flash控件与js进行通信;

……

2.4.   XSS攻击绕过
在应对XSS攻击时，当使用的防御方式不当时，依然可以造成攻击。通常防御不当表现为2种：

* 采用关键字、特殊字符过滤；
* 使用编码方式可被绕过执行javascript；

在具体绕过的方式多种多样，依据不同防御方式进行相关绕过策略。常见绕过方式如下：

2.4.1.    URL双编码绕过
当客户端输入会在服务端进行一次URL解码，且在输出后再进行一次URL解码。而如果过滤规则或编码策略在第一次时进行，则可以绕过防御规则。

原始脚本：

<script>alert(1)</script>

URL双编码脚本：

%253cscript%253ealert%25281%2529%253c/script%253e

2.4.2.    宽字节绕过
XSS宽字节编码绕过主要问题在于2点：

程序没有统一编码;

使用了\对特殊字符进行转义;

程序没有统一编码体现为：前端html使用了宽字节编码，而后台程序或数据库使用了utf-8。这导致转义的特殊字符在前端页面表现为一个宽字节。

宽字节编码主要包含为：GB2312、GBK、GB18030、BIG5、Shift_JIS。

示例如下：

程序使用utf-8编码，html指定为GB2312。

缺陷代码如下：

<script>

var $a= '<?php  echo addslashes($_GET["name"]); ?>'; ); 

//addslashes() 函数对单双引号添加反斜杠。

document.write($a);

</script>

可构造的攻击代码为：

name=%DF’;alert(1);//

经过addslashes处理后为：

name=%DF\’;alert(1);//

\对应URL编码则为%5C，而在宽字节编码下%DF%5C则为"運"。

那么最终name的输出为：運’;alert(1);

2.4.3.    Html5绕过
Html5在原Html4基础上拓展了较多标签与属性，如系统针对特定关键字进行检测或过滤，则很容易使用Html5方式绕过。

Html5引入了许多新的标签，导致可使用新标签绕过过滤器。

<video> <source onerror=”javascript:alert(1)”>

<video onerror=”javascript:alert(1)”><source>

<audio onerror=”javascript:alert(1)”><source>

<input autofocus onfocus=alert(1)>

<select autofocus onfocus=alert(1)>

<textarea autofocus onfocus=alert(1)>

<keygen autofocus onfocus=alert(1)>

由于浏览器的词法分析器会跳过空白和换行之类的无关字符，由此可使用html5实体编码插入到关键字中，绕过已有过滤器：

特殊字符对应Html5实体编码：

&colon; —— 》[冒号]

&NewLine; —— 》 [换行]

可构造XSS：

<a href="javasc&NewLine;ript&colon;alert(1)">click</a>

2.4.4.    js编码绕过
在应对XSS攻击时，多数时候会建议使用html实体编码。但只有客户端输入直接输出在html中使用html实体编码才能防御XSS攻击。除此之外html实体编码防御方式则会被绕过。

场景示例：当客户端输入字符串在返回的json中，并由js获取到json值再插入到对应html中。如果此时后台对输入输出做html实体编码，则可以使用js编码绕过。

Js编码总共包含3种，即：jsunicode、javascript 10进制、javascript 16进制。

伪代码

var name= function();//从返回json中获取对应name值

document.getElementById().innerHTML=name;

此时如果用户输入name值为：

<img src=x onerror=alert(1)>

那么经过html实体编码后获得name值为：

&#60;img src=x onerror=alert&#40;1&#41;&#62;

如果使用JS编码后，则可以绕过html实体编码：

jsunicode：\u003C\u0069\u006D\u0067\u002F\u0073\u0072\u0063\u003D\u0078\u0020\u006F\u006E\u0065\u0072\u0072\u006F\u0072\u003D\u0061\u006C\u0065\u0072\u0074\u0028\u0031\u0029\u003E

javascript 10进制： \074\151\155\147\057\163\162\143\075\170\040\157\156\145\162\162\157\162\075\141\154\145\162\164\050\061\051\076

javascript 16进制： \x3C\x69\x6D\x67\x2F\x73\x72\x63\x3D\x78\x20\x6F\x6E\x65\x72\x72\x6F\x72\x3D\x61\x6C\x65\x72\x74\x28\x31\x29\x3E

2.4.5.    html实体编码绕过
当客户端输入在html标签属性中输出时，因为html本身就会将html实体还原，因此html实体编码是无效的。

可采用html实体编码绕过必须满足2个前提：

1、            客户端输入部分输出在html标签属性中；

2、           后端对特殊字符进行了过滤，如: (<、>、’、“)。

示例如下：

后端过滤伪代码

http://127.0.0.1/user/file=“[控制点]”

关键代码如下：

String file = xssEncode(file);

public String xssEncode(String s) {               

if (s == null || s.equals("")) {

return s; }

StringBuilder sb = new StringBuilder(s.length() + 16);

for (int i = 0; i < s.length(); i++) {

char c = s.charAt(i);

switch (c) {

case '>’:

sb.append(‘’);// 替换成空字符

break;

(…………)   //此处省略其他特殊字符过滤

default:

sb.append(c);

break; }}

return sb.toString();}

前端展示如下：

构造用户请求URL：

http://127.0.0.1/user/file=test" onclick="alert(1)

假设未使用xssEncode进行过滤，前端输出为：

<img onload = "test" onclick="alert(1)">

使用xssEncode进行过滤后，前端输出为：

 <img onload = "test onclick=alert(1)">  //特殊字符被替换掉

采用html实体编码绕过xssEncode过滤器：

原始构造用户请求URL：

http://127.0.0.1/user/file=test" onclick="alert(1)

使用html实体编码构造用户请求URL：

Html10进制：

http://127.0.0.1/user/file=test&#34; onclick=&#34;alert(1)

Html16进制：

http://127.0.0.1/user/file=test&#x22; onclick=&#22;alert(1)

在HTML属性中，会自动对实体字符进行转义。

此时前端页面的输出为：

<img onload = "test&#34; onclick=&#34;alert(1)">

<img onload = "test&#x22; onclick=&#22;alert(1)">

经过html对实体转义后为：

 <img onload = "test" onclick="alert(1)">



2.4.6.    Base64编码绕过
当在html中<a>使用了javascript伪协议href时，可以使用base64编码。

常见场景：评论或留言提交网址，当用户点击该网址可跳转到对应网站。

用户提交内容：

javascript:alert(1);//

后台程序对特殊字符进行了过滤或html属性编码，导致无法在点击链接是触发XSS。

此时可利用base64编码绕过后台的防御方式：

编码前：

javascript:alert(1);//

编码后：

data:text/html;base64, amF2YXNjcmlwdDphbGVydCgxKTsvLw==

在前端页面体现：

<a%20href="data:text/html;base64, amF2YXNjcmlwdDphbGVydCgxKTsvLw==">test<a>

当用户点击该引入超链接时会触发XSS

2.4.7.    畸形编码绕过
除常见的编码绕过外，还存在一些不常见畸形编码绕过。如：UTF-7、US-ASCII等。这些畸形编码大多可以绕过后端服务检测，但触发需要浏览器版本支持。

2.5.   XSS攻击安全编码之道
除去富文本和flash，所有XSS的问题都是编码的问题，在多终端接入前后端分离架构下，后端表现仅提供接口服务。而用户输入可能需要在不同页面中输出，且可能输出位置并不一定相同。因此需要明确用户输入最终在什么地方输出，输出处能够识别的编码方式，这就需要因地制宜的编码输出方案。

2.5.1.    因地制宜的编码方案
Html实体编码
当用户的输入在html中输出，使用html实体编码可以防御XSS。

编码方案一：

import org.apache.commons.lang3.StringEscapeUtils;



String inputStr = "<script>alert(1)</script>";

String secinputStr = StringEscapeUtils.escapeHtml4(inputStr);



编码方案二：

import org.owasp.esapi.ESAPI;



String inputStr = "<script>alert(1)</script>";

String secinputStr =ESAPI.encoder().encodeForHTML(inputStr);

Html属性编码
当用户的输入在html属性中输出，此时由于html本身会将实体编码转义，所以此时必须使用html属性编码，该编码方案集成在ESAPI中。

编码方案：

import org.owasp.esapi.ESAPI;



String inputStr = "<script>alert(1)</script>";

String secinputStr =ESAPI.encoder().encodeForHTMLAttribute(inputStr);

js编码
当用户的输入在js中输出，此类操作本身具备较高风险。虽然ESAPI提交js编码可降低XSS风险，但不能完全避免，应当在开发中尽量杜绝此类方式。

编码方案：

import org.owasp.esapi.ESAPI;



String inputStr = "<script>alert(1)</script>";

String secinputStr =ESAPI.encoder().encodeForJavaScript(inputStr);

css编码
当用户的输入在CSS中输出，ESAPI提供CSS编码函数。

编码方案：

import org.owasp.esapi.ESAPI;



String inputStr = "<script>alert(1)</script>";

String secinputStr =ESAPI.encoder().encodeForCSS(inputStr);

2.5.2.    富文本编码方案
编码方案并不能解决所有场景的XSS问题，当用户的输入必须为富文本时，此时需要采用白名单方式限制可使用的html标签和属性。

可允许的html标签列表：

allowed_tags = ['a', 'abbr', 'acronym', 'b', 'blockquote', 'code','em', 'i', 'li', 'ol', 'pre', 'strong', 'ul','h1', 'h2', 'h3', 'p', 'img']

 

可允许的html属性列表：

allowed_attrs = {'*': ['class'],

'a': ['href', 'rel'],

'img': ['src', 'alt'],}

2.5.3.    Flash安全方案
防御Flash型XSS攻击遵循3个原则即可：

原则一：

不使用已知存在XSS的swf文件；

 

原则二：判定flash是否有必要与宿主页面进行通信

Flash网络通信依赖于2个重要属性：

allowScriptAccess：

设置为never，禁止任意SWF文件与宿主页面javascript通信。

allowNetworking：

设置为none，禁止任何网络通信。



原则三：关键过滤

Flash必须与javascript通信，对传入ExternalInterface.call()值进行判断和过滤。

2.5.4.    XSS攻击防御总结
在进行XSS防御时，总体上可遵从4大法则。

法则一：明确输出位置

客户端的输入要明确最终在哪输出，仅仅使用html实体编码无法阻止所有攻击，如：输出位置在html属性中、js中。

禁止将客户端输入输出在js中，即使做了javascript编码也可能触发XSS。

 

法则二：禁用通用拦截器

通用拦截器无法满足需要不同编码方式的需求，当明确输出位置能够识别编码后，对可采用编码绕过的字符进行转义，如: （\、&、;、’等），从而绕过通用拦截器。



法则三：Cookie保护（httponly、csp）

XSS攻击目的是为了获取用户cookie，因此set cookie httponly，防止通过js获取用户cookie，同时可采用csp方式禁止加载外部js。



法则四：统一编码方式

建议采用统一的编码(UTF-8)方式，同一个世界同一个utf8。

