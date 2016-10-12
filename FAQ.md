本 FAQ 是根据 “WeUI 交流群”中，群友咨询比较频繁的问题（不一定跟 WeUI 有关），以及群友讨论给出的解答整理的，不保证是最佳答案，仅供参考。

**X5 相关问题，请移步到 http://x5.tencent.com/guide?id=2001**

---

- 问：制作 Slider/Swiper/幻灯片功能，有哪些js库推荐？
  
  答：推荐功能强大的 https://github.com/nolimits4web/swiper 

  如果仅限于移动端简单的滑动需求，可以试试 https://github.com/wechatui/swiper

---

- 问：制作单页面应用（SPA，single page application），有哪些库/路由推荐？

  答：网友推荐：

    - https://github.com/flatiron/director 
    - https://github.com/zhaoda/spa
    - http://git.oschina.net/diqye/route.js

---

- 问：微信 Android 客户端 X5 有哪些已知问题？如何解决？

  答：详见 https://www.qianduan.net/qqliu-lan-qi-x5nei-he-wen-ti-hui-zong （2015年9月整理）

---

- 问：有没有 X5 的 caniuse ？

  答： 详见 http://res.imtt.qq.com/tbs/incoming/home.html

---

- 问：开发微信 Web 应用，有没有像 Chrome DevTools 那样的调试工具？

  答：如果是进行功能调试，可以使用微信官方发布的调试工具 http://mp.weixin.qq.com/wiki/10/e5f772f4521da17fa0d7304f68b97d7e.html 
    
    如果必须调试 X5 相关的问题，可以使用 QQ 浏览器团队发布的调试工具 http://blog.qqbrowser.cc

---

- 问：X5 有哪些调试技巧？

  答：网友整理，在聊天输入框输入：

| 指令 | 含义|
|------|----|
|//gettbs|获取TBS版本号及其相关信息|
|//deletetbs|删除微信目录下app_tbs目录，下次进入webview界面触发tbs静默下载|
|//settbs 1 1 1,99999999|配置微信后台服务的拉取逻辑，并非所有场景下都能立即成功|
|//settbs 0 0 0,0|手动拉取下载X5内核|

---

问：如何隐藏QQ右上角按钮和菜单栏？

答：在网址后面加上参数“_wv=XXX”

|_wv|含义|
|---|---|
|1|显示右上角，隐藏底部菜单|
|2|隐藏右上角，显示底部菜单|
|3|隐藏右上角，隐藏底部菜单|
|4|显示右上角，显示底部菜单|

例如，显示右上角，隐藏底部菜单：https://weui.github.io/weui?_wv=1   
