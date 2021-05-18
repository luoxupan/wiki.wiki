## CSS画出一个美丽的滚动条
```css
::-webkit-scrollbar-track {
  background-color: transparent;
}

::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

::-webkit-scrollbar-thumb {
  background-color: #dedee3;
  border-radius: 4px;
}

::-webkit-scrollbar-corner {
  background-color: transparent;
}
```

## 没有高度的inline-block，父元素却有高度
```html
<div style="background-color: red;">
  <div style="display: inline-block;"></div>
</div>
```
来自 http://www.w3.org/TR/CSS2/visuren.html#inline-boxes

**inline-block**

This value causes an element to generate an inline-level block container. The inside of an inline-block is formatted as a block box, and the element itself is formatted as an atomic inline-level box.

**inline**

This value causes an element to generate one or more inline boxes.

每个inline-block元素都会没看做line-level的box，他们在他们自己的inline formatting 上下文中被视为一个透明的box，所以会占据空间。

## BigInt

`BigInt` 是一种特殊的数字类型，它提供了对任意长度整数的支持。

创建 `bigint` 的方式有两种：在一个整数字面量后面加 `n` 或者调用 BigInt 函数，该函数从字符串、数字等中生成 bigint。
```js
const bigint = 1234567890123456789012345678901234567890n;

const sameBigint = BigInt("1234567890123456789012345678901234567890");

const bigintFromNumber = BigInt(10); // 与 10n 相同
```
如果有需要，我们应该显式地转换它们：使用 `BigInt()` 或者 `Number()`，像这样：
```js
let bigint = 1n;
let number = 2;

// 将 number 转换为 bigint
alert(bigint + BigInt(number)); // 3

// 将 bigint 转换为 number
alert(Number(bigint) + number); // 3
```

## setTimeout [第二个参数的含义](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/EventLoop#%E6%B7%BB%E5%8A%A0%E6%B6%88%E6%81%AF)

> 第二个参数默认(最小值)为1ms

函数 setTimeout 接受两个参数：待加入队列的消息和一个时间值（可选，默认为 0）。**这个时间值代表了消息被实际加入到队列的最小延迟时间**。如果队列中没有其它消息并且栈为空，在这段延迟时间过去之后，消息会被马上处理。但是，如果有其它消息，setTimeout 消息必须等待其它消息处理完。因此第二个参数仅仅表示最少延迟时间，而非确切的等待时间。

下面的例子演示了这个概念（setTimeout 并不会在计时器到期之后直接执行）：

```js
const s = new Date().getSeconds();

setTimeout(function() {
  // 输出 "2"，表示回调函数并没有在 2000 毫秒之后立即执行
  console.log("Ran after " + (new Date().getSeconds() - s) + " seconds");
}, 2000);

while(true) {
  if(new Date().getSeconds() - s >= 5) {
    console.log("Good, looped for 2 seconds");
    break;
  }
}
/**
 * 上述代码是怎么执行的:
 * 1. 回调函数进入Event Table并注册,计时开始。
 * 2. 执行while代码，很慢，非常慢，计时仍在继续。
 * 3. 2秒到了，计时事件timeout完成，回调函数进入Event Queue，但是while代码也太慢了吧，还没执行完，只好等着。
 */
```

## setInterval

上面说完了`setTimeout`，当然不能错过它的孪生兄弟`setInterval`。他俩差不多，只不过后者是循环的执行。对于执行顺序来说，`setInterval`会每隔指定的时间将注册的函数置入Event Queue，如果前面的任务耗时太久，那么同样需要等待。
唯一需要注意的一点是，对于`setInterval(fn,ms)`来说，我们已经知道不是每过ms秒会执行一次fn，而是每过ms秒，会有fn进入Event Queue。 **一旦setInterval的回调函数fn执行时间超过了延迟时间ms，那么就完全看不出来有时间间隔了。** 这句话请读者仔细品味。



## BFC

> BFC （块级格式化上下文），是一个独立的渲染区域，让处于 BFC 内部的元素与外部的元素相互隔离，使内外元素的定位不会相互影响。

触发条件:

* 根元素
* position: absolute/fixed
* display: inline-block / table
* float 元素
* overflow !== visible


## 盒模型
> 盒模型是css中重要的基础知识，也是必考的基础知识

盒模型的组成，由里向外content,padding,border,margin.

在IE盒子模型中，width表示content+padding+border这三个部分的宽度

在标准的盒子模型中，width指content部分的宽度

box-sizing的使用
```js
box-sizing: content-box 是W3C盒子模型
box-sizing: border-box 是IE盒子模型
```
box-sizing的默认属性是content-box

## 画一条0.5px的直线

> 考查的是css3的transform
```js
height: 1px;
transform: scale(0.5);
```

> 用svg划线

## 导致内存泄漏有主要以下几点：

* 全局变量没有手动销毁，因为全局变量不会被回收闭包
* 闭包中的变量被全局对象引用，则闭包中的局部变量不能释放
* 监听事件添加后，没有移除，会导致内存泄漏

## 浏览器如何预览图片，假设我要上传图片，未上传前我想在浏览器看到我待上传的图片？

## 文件上传如何实现？，除了input还有什么别的方法？

## 精确获取页面元素位置的方式[getBoundingClientRect](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/getBoundingClientRect)

那就是使用getBoundingClientRect()方法。它返回一个对象，其中包含了left、right、top、bottom四个属性，分别对应了该元素的左上角和右下角相对于浏览器窗口（viewport）左上角的距离。
```js
var X = this.getBoundingClientRect().left;
var Y = this.getBoundingClientRect().top;
// 再加上滚动距离，就可以得到绝对位置
var X = this.getBoundingClientRect().left+document.documentElement.scrollLeft;
var Y = this.getBoundingClientRect().top+document.documentElement.scrollTop; 
```

# 事件循环机制

1. 由于JavaScript是单线程
2. JavaScript代码执行过程中，除了依靠函数调用栈来搞定函数的执行顺序外，还依靠任务队列(task queue)来搞定另外一些代码的执行。
3. 任务队列又分为macro-task（宏任务）与micro-task（微任务），在最新标准中，它们被分别称为task与jobs。
4. macro-task大概包括: **script(整体代码), setTimeout, setInterval, setImmediate, I/O, UI rendering。**
5. micro-task大概包括: **process.nextTick, Promise**, Object.observe(已废弃), MutationObserver(html5新特性)
6. setTimeout/Promise等我们称之为任务源。来自不同任务源的任务会进入到不同的任务队列，而进入任务队列的是他们指定的具体执行任务。


### new Function
```js
var sum = new Function('func', 'func((a, b) => console.log(a + b))');
sum((cb) => cb(12, 3))
```

---

# [闭包](https://zhuanlan.zhihu.com/p/22486908?refer=study-fe)

> 「函数」和「函数内部能访问到的变量」（也叫环境）的总和，就是一个闭包。

> [闭包的优点] 保存作用域，隔离环境
    
``` js
var local = "变量";
function foo() {
  console.log(local);
}
```
---

# 用原生JavaScript实现事件代理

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

# 用正则匹配,替换目标字符串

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

# arguments 转化为数组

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

### ⊙ 记住“visibility:hidden”和“display：none”之间的不同，“visibility:hidden”将元素设置为不可见，但是同样在布局上占领一定空间（例如，它会被渲染成为空盒子），但是“display:none”的元素是将节点从整个render tree中移除，所以不是布局中的一部分

## this都是指向实例化对象

----


# Webpack `Tree Shaking`
1. 保证代码是es module, @babel/preset-env的modules设置为false（防止webpack把代码编译成CommonJS规范）
2. 将webpack的optimization.usedExports设置为true, production环境默认设置为true（webpack编译时在代码里打上“unused harmony export ***”标记）
3. webpack将代码压缩的时候（mode为"production"自动压缩）会把标记为“unused harmony export ***”的代码删除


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



