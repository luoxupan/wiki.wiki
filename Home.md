
### new Function
```js
var sum = new Function('func', 'func((a, b) => console.log(a + b))');
sum((cb) => cb(12, 3))
```

### &sect; [jsonp](https://zhuanlan.zhihu.com/p/22600501?refer=study-fe)
        
``` js
<script>
  var url = 'http://api.ygxqqx.com/weather.php?callback=__onGetData__';
	window.__onGetData__ = function(ret) {
    console.log(ret);
	}
	function jsonp(url) {
    var script = document.createElement('script');
    script.src = url;
    document.head.appendChild(script);
    document.head.removeChild(script);
	}
	jsonp(url);
</script>
```
---

# &sect; [闭包](https://zhuanlan.zhihu.com/p/22486908?refer=study-fe)

> 「函数」和「函数内部能访问到的变量」（也叫环境）的总和，就是一个闭包。

> [闭包的优点] 保存作用域，隔离环境
    
``` js
var local = "变量";
function foo() {
  console.log(local);
}
```
---

# &sect; 用原生JavaScript实现事件代理

``` js
function delegate(element, targetSelector, type, handler) {
  element.addEventListener(type, function(event) {
    var event = event || window.event;
    var targets = Array.prototype.slice.call(element.querySelectorAll(targetSelector));
    var target = event.target || event.srcElement;;
    if (targets.indexOf(target) != -1) {
      return handler.apply(target, arguments);
    }
  }, false);
}
```
----

# &sect; 用正则匹配,替换目标字符串

``` js
function icdSearchProcess(srchStr, icdMap) { // srchStr为处理的字符串，icdMap为替换规则的JSON数据格式
  var reg1 = /(\[就诊\.诊断\.标准化后的诊断名称\])\s+?(包含|不包含)\s+?([\u4E00-\u9FFF\w,]+)/g;
  var reg2 = /(\[就诊\.诊断\.标准化后的疾病编码（ICD10）\])\s+?(包含|不包含)\s+?([\w,]+)/g;

  var regReplaceFunc = function (match, m1, m2, m3) { // 替换函数，m1，m2，m3 分别为对应匹配到的字符串                         
    var array = m3.split(",");
    var mm3 = "";
    for (var i = 0; i < array.length; ++i) {
      if (icdMap[array[i]] && icdMap[array[i]] !== "") {
        mm3 = mm3 + "," + icdMap[array[i]];
      }
    }

    if (mm3 !== "") {
      mm3 = mm3.substr(1);
      if (m1 === "[就诊.诊断.标准化后的诊断名称]") {
        return "[就诊.诊断.标准化后的疾病编码（ICD10）]" + " " + m2 + " " + mm3;
      } else {
        return m1 + " " + m2 + " " + mm3;
      }
    } else {
      return match;
    }
  };
  var retVal = srchStr.replace(reg2, regReplaceFunc);
  return retVal.replace(reg1, regReplaceFunc);
}
```
---
# &sect; for...in 遍历的方式带来的情况

### The reason is that one construct:

``` js
var a = []; // Create a new empty array.
a[5] = 5;   // Perfectly legal JavaScript that resizes the array.

for (var i = 0; i < a.length; i++) {
  // Iterate over numeric indexes from 0 to 5, as everyone expects.
  console.log(a[i]);
}

/* Will display:
   undefined
   undefined
   undefined
   undefined
   5
*/
```

### can sometimes be totally different from the other:

``` js
var a = [];
a[5] = 5;
for (var x in a) {
  // Shows only the explicitly set index of "5", and ignores 0-4
  console.log(x);
}

/* Will display:
   5
*/
```

### Also consider that JavaScript libraries might do things like this, which will affect any array you create:

``` js
// Somewhere deep in your JavaScript library...
Array.prototype.foo = 1;

// Now you have no idea what the below code will do.
var a = [1, 2, 3, 4, 5];
for (var x in a){
  // Now foo is a part of EVERY array and 
  // will show up here as a value of 'x'.
  console.log(x);
}

/* Will display:
   0
   1
   2
   3
   4
   foo
*/
```
----

# &sect; arguments 转化为数组

### 使用Array的slice方法

``` js
Array.prototype.slice.call(arguments);
```
### 使用原生JavaScript实现自己的slice方法

``` js
Array.prototype.slice = function(start, end) {
  var ret = [];
  start = start || 0;
  end = end || this.length;
  for (let i = start; i < end; ++i) {
    ret.push(this[i]);
  }
  return ret;
};
function test_slice() {
  console.log(Array.prototype.slice.call(arguments));
}
test_slice(1, 2, 3, 5);
// [ 1, 2, 3, 5 ]
```
----
# ⊙ JavaScript 判断是否为数组
```js
function isArray(value){
  if (typeof Array.isArray === 'function') {
    return Array.isArray(value); 
  } else {
    return Object.prototype.toString.call(value) === '[object Array]'; 
  }
}
```

记住“visibility:hidden”和“display：none”之间的不同，“visibility:hidden”将元素设置为不可见，但是同样在布局上占领一定空间（例如，它会被渲染成为空盒子），但是“display:none”的元素是将节点从整个render tree中移除，所以不是布局中的一部分 

## this都是指向实例化对象

----


**Webpack** `Tree Shaking`
1. 保证代码是es module, @babel/preset-env的modules设置为false（防止webpack把代码编译成CommonJS规范）
2. 将webpack的optimization.usedExports设置为true, production环境默认设置为true（webpack编译时在代码里打上“unused harmony export ***”标记）
3. webpack将代码压缩的时候（mode为"production"自动压缩）会把标记为“unused harmony export ***”的代码删除

### 拆箱转换
在 JavaScript 标准中，规定了 ToPrimitive 函数，它是对象类型到基本类型的转换（即，拆箱转换）。

对象到 String 和 Number 的转换都遵循“先拆箱再转换”的规则。通过拆箱转换，把对象变成基本类型，再从基本类型转换为对应的 String 或者 Number。

拆箱转换会尝试调用 valueOf 和 toString 来获得拆箱后的基本类型。如果 valueOf 和 toString 都不存在，或者没有返回基本类型，则会产生类型错误 TypeError。
```js
var o = {
  valueOf : () => {console.log("valueOf"); return {}},
  toString : () => {console.log("toString"); return {}}
}

o * 2
// valueOf
// toString
// TypeError
```
我们定义了一个对象 o，o 有 valueOf 和 toString 两个方法，这两个方法都返回一个对象，然后我们进行 o*2 这个运算的时候，你会看见先执行了 valueOf，接下来是 toString，最后抛出了一个 TypeError，这就说明了这个拆箱转换失败了。到 String 的拆箱转换会优先调用 toString。

我们把刚才的运算从 o*2 换成 String(o)，那么你会看到调用顺序就变了。
```js
var o = {
  valueOf : () => {console.log("valueOf"); return {}},
  toString : () => {console.log("toString"); return {}}
}

String(o)
// toString
// valueOf
// TypeError
```
在 ES6 之后，还允许对象通过显式指定 @@toPrimitive Symbol 来覆盖原有的行为。
```js
var o = {
  valueOf : () => {console.log("valueOf"); return {}},
  toString : () => {console.log("toString"); return {}}
}

o[Symbol.toPrimitive] = () => {console.log("toPrimitive"); return "hello"}

console.log(o + "")
// toPrimitive
// hello
```



### 如何比较0.1 + 0.2 === 0.3
> Math.abs(0.1 + 0.2 - 0.3) <= Number.EPSILON

> Number.EPSILON是JavaScript 提供的最小精度值

### [当浏览器遇到一个 script 标记时，DOM 构建将暂停，直至脚本完成执行。](https://developers.google.com/web/fundamentals/performance/critical-rendering-path/adding-interactivity-with-javascript)
![image](https://user-images.githubusercontent.com/7278711/101481958-e67da580-3990-11eb-8d55-27554e9618ec.png)


### Cookie
HTTP 协议是无状态的，主要是为了让 HTTP 协议尽可能简单，使得它能够处理大量事务。HTTP/1.1 引入 Cookie 来保存状态信息。

Cookie 是服务器发送到用户浏览器并保存在本地的一小块数据，它会在浏览器之后向同一服务器再次发起请求时被携带上，用于告知服务端两个请求是否来自同一浏览器。由于之后每次请求都会需要携带 Cookie 数据，因此会带来额外的性能开销（尤其是在移动环境下）。

### Session
除了可以将用户信息通过 Cookie 存储在用户浏览器中，也可以利用 Session 存储在服务器端，存储在服务器端的信息更加安全。

Session 可以存储在服务器上的文件、数据库或者内存中。也可以将 Session 存储在 Redis 这种内存型数据库中，效率会更高。

使用 Session 维护用户登录状态的过程如下：

用户进行登录时，用户提交包含用户名和密码的表单，放入 HTTP 请求报文中；
服务器验证该用户名和密码，如果正确则把用户信息存储到 Redis 中，它在 Redis 中的 Key 称为 Session ID；
服务器返回的响应报文的 Set-Cookie 首部字段包含了这个 Session ID，客户端收到响应报文之后将该 Cookie 值存入浏览器中；
客户端之后对同一个服务器进行请求时会包含该 Cookie 值，服务器收到之后提取出 Session ID，从 Redis 中取出用户信息，继续之前的业务操作。
应该注意 Session ID 的安全性问题，不能让它被恶意攻击者轻易获取，那么就不能产生一个容易被猜到的 Session ID 值。此外，还需要经常重新生成 Session ID。在对安全性要求极高的场景下，例如转账等操作，除了使用 Session 管理用户状态之外，还需要对用户进行重新验证，比如重新输入密码，或者使用短信验证码等方式。

### 浏览器禁用 Cookie
此时无法使用 Cookie 来保存用户信息，只能使用 Session。除此之外，不能再将 Session ID 存放到 Cookie 中，而是使用 URL 重写技术，将 Session ID 作为 URL 的参数进行传递。

### Cookie 与 Session 选择
Cookie 只能存储 ASCII 码字符串，而 Session 则可以存储任何类型的数据，因此在考虑数据复杂性时首选 Session；
Cookie 存储在浏览器中，容易被恶意查看。如果非要将一些隐私数据存在 Cookie 中，可以将 Cookie 值进行加密，然后在服务器进行解密；
对于大型网站，如果用户所有的信息都存储在 Session 中，那么开销是非常大的，因此不建议将所有的用户信息都存储到 Session 中。

### 讲解一下HTTPS的工作原理

HTTPS在传输数据之前需要客户端（浏览器）与服务端（网站）之间进行一次握手，在握手过程中将确立双方加密传输数据的密码信息。TLS/SSL协议不仅仅是一套加密传输的协议，更是一件经过艺术家精心设计的艺术品，TLS/SSL中使用了非对称加密，对称加密以及HASH算法。握手过程的简单描述如下：

* 浏览器将自己支持的一套加密规则发送给网站。

* 网站从中选出一组加密算法与HASH算法，并将自己的身份信息以证书的形式发回给浏览器。证书里面包含了网站地址，加密公钥，以及证书的颁发机构等信息。

* 获得网站证书之后浏览器要做以下工作
    * a) 验证证书的合法性（颁发证书的机构是否合法，证书中包含的网站地址是否与正在访问的地址一致等），如果证书受信任，则浏览器栏里面会显示一个小锁头，否则会给出证书不受信的提示。
    * 如果证书受信任，或者是用户接受了不受信的证书，浏览器会生成一串随机数的密码，并用证书中提供的公钥加密。
    * 使用约定好的HASH计算握手消息，并使用生成的随机数对消息进行加密，最后将之前生成的所有信息发送给网站。
* 网站接收浏览器发来的数据之后要做以下的操作：
    * a) 使用自己的私钥将信息解密取出密码，使用密码解密浏览器发来的握手消息，并验证HASH是否与浏览器发来的一致。
    * b) 使用密码加密一段握手消息，发送给浏览器
* 浏览器解密并计算握手消息的HASH，如果与服务端发来的HASH一致，此时握手过程结束，之后所有的通信数据将由之前浏览器生成的随机密码并利用对称加密算法进行加密。

### 讲解一下https对称加密和非对称加密。

对称加密：
发送方和接收方需要持有同一把密钥，发送消息和接收消息均使用该密钥。相对于非对称加密，对称加密具有更高的加解密速度，但双方都需要事先知道密钥，密钥在传输过程中可能会被窃取，因此安全性没有非对称加密高。
非对称加密：
接收方在发送消息前需要事先生成公钥和私钥，然后将公钥发送给发送方。发送放收到公钥后，将待发送数据用公钥加密，发送给接收方。接收到收到数据后，用私钥解密。
在这个过程中，公钥负责加密，私钥负责解密，数据在传输过程中即使被截获，攻击者由于没有私钥，因此也无法破解。
非对称加密算法的加解密速度低于对称加密算法，但是安全性更高。

### [css会不会阻塞js加载、执行](https://juejin.im/post/6844903667733118983)
1. css加载不会阻塞DOM树的解析
2. css加载会阻塞DOM树的渲染
3. css加载会阻塞后面js语句的执行、

### [阻塞渲染的 CSS](https://developers.google.com/web/fundamentals/performance/critical-rendering-path/render-blocking-css)
![image](https://user-images.githubusercontent.com/7278711/101467187-f8554d80-397c-11eb-978b-54575900c33e.png)
![image](https://user-images.githubusercontent.com/7278711/101467404-3bafbc00-397d-11eb-85ec-36d65e314249.png)


#### webkit渲染过程

![1659db14e773f9cc](https://user-images.githubusercontent.com/7278711/99475339-4f24c400-2989-11eb-8690-78ff342bcbce.png)

#### Gecko渲染过程

![image](https://user-images.githubusercontent.com/7278711/99475361-5a77ef80-2989-11eb-8f2a-25219e7c1a99.png)

从上面两个流程图我们可以看出来，浏览器渲染的流程如下：

HTML解析文件，生成DOM Tree，解析CSS文件生成CSSOM Tree
将Dom Tree和CSSOM Tree结合，生成Render Tree(渲染树)
根据Render Tree渲染绘制，将像素渲染到屏幕上。

从流程我们可以看出来

DOM解析和CSS解析是两个并行的进程，所以这也解释了为什么CSS加载不会阻塞DOM的解析。
然而，由于Render Tree是依赖于DOM Tree和CSSOM Tree的，所以他必须等待到CSSOM Tree构建完成，也就是CSS资源加载完成(或者CSS资源加载失败)后，才能开始渲染。因此，CSS加载是会阻塞Dom的渲染的。
由于js可能会操作之前的Dom节点和css样式，因此浏览器会维持html中css和js的顺序。因此，样式表会在后面的js执行前先加载执行完毕。所以css会阻塞后面js的执行。

### 关于this如何被设置有四个规则：
1. foo()：非strict模式中，将this设置为全局对象；在strict模式中，this将会是undefined。
2. obj1.foo()：将this设置为对象obj1。
3. foo.call(obj2)：将this设置为对象obj2。
4. new foo()：将this设置为一个新的空对象。

### 闭包的理解，优缺点
> 保存作用域，隔离环境



