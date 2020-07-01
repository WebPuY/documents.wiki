H5与app的交互，包含两类，

* 一类是浏览器中的h5页面与毫不相关的第三方app之间的交互

* 一类是通过webview嵌入在app 内的h5和宿主app之间的交互

在waitinglist活动中， h5网页分享则是第一类，而在app 内点击开户按钮则是第二类的交互

## 一、H5网页与第三方app交互
h5页面打开app，一般有以下三种方式：

1. 直接使用 location.href = 对应调起app的协议
2. Universal Link：（ios定义的一种方式，在没有安装app会直接跳应用商店）
3. 通过sdk的形式
痛点： 由于浏览器没有权限知道系统是否安装某个app， 当使用这些方式调用未安装的app时安卓和ios将会有一些不够友好的体验。

在h5页面发起跳转行为后：

### 安卓未安装此app：则页面没有任何变化，不会跳转，也不会有相关提示信息；

### IOS未安装此app：  则会弹出“Safari浏览器打不开改网页，因为网址无效“的确认框。点击了确认框之后就停留在当前的h5页面

解决：

现有的解决方案是通过一个定时器判断页面可见性，以及操作时间。来间接的判断，如果安装了该app则应该去跳转打开。而在一定的时间后页面仍可见，说明没有安装此app。然后进行相应的容错逻辑。

这个方法的缺点是： 安装了app 的用户跳转后，很快的时间又转回h5页面，可能会执行未安装的逻辑。

// 示例：
testApp = (appLink, linkObj) => {
    const GlobalVars = {
      isIOS: navigator.userAgent.match(/(iPhone|iPod|iPad);?/i),
      isAndroid: navigator.userAgent.match(/android/i)
    }

		//  跳转app链接
    window.location.href = appLink
    let _clickTime = +new Date()
    function check (elsTime) {
      if (elsTime > 2600 || document.hidden || document.webkitHidden) {
        return false
      } else {
				// 未安装， 跳应用商店
        window.location.href = GlobalVars.isIOS
          ? linkObj.iphoneAppStoreUrl
          : linkObj.androidDLUrl
      }
    }
    // 启动间隔 20ms 运行的定时器，并检测累计消耗时间是否超过 3000ms，超过则结束
    let _count = 0
    let intHandle
    intHandle = setInterval(function () {
      _count++
      let elsTime = +new Date() - _clickTime
      if (_count >= 100 || elsTime > 2500) {
        clearInterval(intHandle)
        check(elsTime)
      }
    }, 25)
  }

## 二、webview中h5与原生app交互
app与内嵌的h5页面交互，一般有以下两种方式：

1. 由 h5 发起一个自定义协议请求，app 拦截这个请求后，再由 app 调用 h5 中的回调函数
2. 由 app 向 h5 注入一个全局 js 对象，然后在 h5 直接访问这个对象

### 方法1: h5发起一个自定义协议请求的步骤

由app自定义协议：例如 anan://action?module=app&type=doShare&pamas...

在h5定义回调函数， 比如window.bridge = { getSum: value ⇒ {} , ... }

h5在需要的地方发起那个约定好的协议： location.href = anan://action?module=app&type=doShare&pamas...

app拦截请求后，可以拿到协议上传过去的参数， 进行相应的操作（比如： 调起app的某个页面）

由app调用h5的回调函数

示例代码： if (navigator.userAgent.indexOf('zabankapp') !== -1) { window.location.href = 'anan://action?module=app&type=doShare&pamas...' }

//在不需要app执行回调，仅向app传递某些参数的情况，仅执行第三步发起约定的协议请求即可

### 方法2: app向h5注入一个全局对象

首先在app内要定义好给h5 的全局对象

然后 h5直接调用即可： window.appSdk.double(10)

// 示例代码 安卓代码：定义给H5使用 webview.addJavascriptInterface(new Object() { @JavascriptInterface public int double(value) { return value * 2; } //...其他函数 }, "appSdk");

// 在h5仅这样操作即可 window.appSdk.double(10)