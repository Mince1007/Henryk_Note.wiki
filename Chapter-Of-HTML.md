## 1.js、css如何影响页面DOMTree构建
js加载影响DOM树的构建；css加载影响js的

## 2.如何实现浏览器内多个不同Tab通信
* **BroadCast Channel**：广播频道，允许同源的不同浏览器窗口，Tab页，frame或者 iframe 下的不同文档之间相互通信
* **localstorage**: 浏览器不同标签共用的缓存空间，可用于不同标签页之间的通信 
* **setInterval + cookie**: 通过定时更新cookie信息，检测cookie变化实现不同标签页通信 
* **sharedWorker**: 可被多个window同时使用，仅限同源下 
* **websocket**: 全双工通信 
* **postMessage**: 可用于不同tab通信，前提是两个标签页有依赖关系，可以获取到另一个页面的window对象 

## 3.理解生命周期DOMContentLoaded、load、beforeUnload、unload
* **DOMContentLoaded**: 
DOM树已经构建完成（但像 <img> 和样式表之类的外部资源可能尚未加载完成），DOM解析过程中遇到<script>脚本，会等待js脚本加载完，因为js脚本可能会操作DOM 
使用async、document.createElement('script')动态生成的script脚本，则会异步执行，不阻塞DOMContentloaded 
样式文件不会阻塞DOMContentLoaded，但会阻塞js脚本的执行，因为js脚本可能会获取元素的样式，所以DOMContentLoaded等待脚本时，也在等待脚本前面的样式 
* **load**: 整个页面加载完，会window的load，可以通过unload属性获取该事件 
* **window.onbeforeUnload**: 用户出发了离开页面的导航（navigation）， 或者用户将关闭页面，可以捕获事件进行确认 
* **window.onunload**: 用户离开页面时触发，可以在这里将用户使用数据收集，通过navigation.sendBeacon(url, data)发送请求（在后台发送数据，转换到另外一个页面不会有延迟：浏览器离开页面，但仍然在执行 sendBeacon）

