### 问题:
我们在app中添加了firebase crash监控后，可以看到线上app react native模块crash的日志。crash监控如下所示：

![image.png](https://upload-images.jianshu.io/upload_images/2387946-d3dc639204e85c03.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

仔细研究这个监控日志就会发现能辅助定位问题的有效信息特别少，目前看有用的就这一句
````TypeError: undefined is not an object (evaluating 'G.default.loanData.product')````
这个时候用.loanData.product做关键字在代码中做全局搜索，运气好能直接定位；运气不好就会搜出来一堆疑似代码然后在里面做人工排查，特别耗时耗力。

### 原理
React Native 打包和运行，也是有模式区分的，分为 Debug 和 Release 两种模式的区分。

* Debug 模式下，会从本地开启一个 Packager 服务，然后 App 运行起来之后，直接从服务里拉取最新的编译后的 JS 代码。这样可以在开发阶段，做到代码实时更新的效果，只需要在设备上，重新 Load 一下即可。  debug模式下js出现crash 的情况，会以红屏显示。直接提示详细的错误堆栈信息。非常容易快速定位问题。
* Release 模式下：以Android端为例，ReactNative 会将 JS 代码整体打包封装，最终会合并到apk文件中。最终程序运行的时候回去apk中加载 JS 代码。这样的逻辑被封装在 ReactInstanceManager 类的 recreateReactContextInBackgroundInner() 方法中。在Release模式下，则直接出现闪退（或者ANR）。这时就会捕捉到文章开头提到的crash日志。

具体打包时我们采用的是如下命令：
react-native bundle
–entry-file ,ios或者android入口的js名称，比如index.android.js或者index.ios.js
–platform ,平台名称(ios或者android)
–dev ,设置为false的时候将会对JavaScript代码进行优化处理
–bundle-output, 生成的jsbundle文件，同时可以指定生成文件的路径
–assets-dest 图片以及其他资源存放的目录

**Android端的用法：**

react-native bundle --entry-file index.android.js 
--bundle-output ./android/app/src/main/assets/index.android.bundle 
--platform android --assets-dest ./android/app/src/main/res --dev false

**iOS端的用法：**

react-native bundle --entry-file index.ios.js 
--bundle-output ./ios/main.jsbundle --platform ios --assets-dest ./ios --dev false

那么为什么release模式下会出现crash日志难以定位的问题？
原因其实已经不难猜到——**release模式下RN代码被混淆过**。 既然有混淆，必然会在混淆过程中产生映射文件。我们只**需要拿到映射文件，根据其中的映射关系数据对crash日志做处理就能做到对react native crash日志的精确定位**。（这里处理映射数据需要用到Google的库——source-map）

react native提取映射文件非常简单。回到上面的react-native bundle，只需要在这个命令后面再增加一个**--sorcemap-output**字段指定生成的映射文件的路径和名称即可。

### 实现

* 第一步，生成sourcemap文件。Android端我们对react.gradle文件做修改，增加--sorcemap-output。如下图所示：

   IOS端我们修改react-native-xcode.sh文件，如下图所示：
![image.png](https://upload-images.jianshu.io/upload_images/2387946-4b459df8d1b607b4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

（安卓同事补充：）
  *Android端我们对react.gradle文件做修改，增加--sorcemap-output。如下图所示：*
![image.png](https://upload-images.jianshu.io/upload_images/2387946-900a441ac9072dd1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* 第二步，搭建工具代码运行环境。这里以Mac环境为例。
首先先安装source-map库。npm install source-map
其次准备VS Code环境，并且给VS Code 安装插件code runner。以便我们可以直接在VS Code中执行js代码。

* 第三步，处理数据精确定位Crash日志。准备好crash日志对应版本的sourceMap文件，在VS Code中执行以下代码就能得到精确定位信息

````
var sourceMap = require('source-map');
var fs = require('fs');

// This does not account for multiple files in stack trace right now
var map = fs.readFileSync('/Users/xiepengfei/Desktop/1.0.11.1_318/index.android.bundle.map');
map = JSON.parse(map);
const whatever = sourceMap.SourceMapConsumer.with(map, null, consumer => {
console.log(
    consumer.originalPositionFor({
      line: 1756,
      column: 1686
    })
  );
})
````

### 结果

回到文章开头提到的crash日志，日志中stack后面跟着的这段信息：
stack:
value@1756:1686
S@1048:8286
n@1048:8182

根据 **value@1756:1686**，执行上面的sourcemap转换代码。精确的定位到了发生crash的文件和代码行数。
````
{ source:
   '/Volumes/ext/jenkins/workspace/prod-bank-android/react-native/Loan/viewModel/LoanQuickApplyVM.tsx',
  line: 72,
  column: 35,
  name: 'product' }
````

![image.png](https://upload-images.jianshu.io/upload_images/2387946-9232c80c15a99cdb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 后续优化
目前虽然解决了react native crash日志的精确定位问题，但只是一个本地的脚本工具，而且工具化程度还不高。 不能做成一个和firebase 关联的全自动程序，做到直接在firebase线上后台显示信息。后期将针对这些弊端做深入优化。


