## 关于 TamperMonkey

本组织中的很多外挂都是用 userscript 写的。
Userscript 就是能够挂载到浏览器里、在网页载入时运行的脚本。

TamperMonkey（油猴）是一个能够管理 userscript 的浏览器插件。
要安装 TamperMonkey，请访问对应浏览器的官方扩展商店页面：

- [Firefox 扩展商店](
	https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/
)
- [Chrome 扩展商店](
	https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo
)（自备梯子)
- [Edge 扩展商店](
	https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd
)

安装完成之后，便可以装载本仓库里大部分的外挂工具了。

## 如何挂载 userscript

这里以[畅课](畅课-Hack)外挂为例，首先打开其[发布页](
	https://github.com/WangNianyi2001/CUC-Life-Hack/blob/master/TronClass/dist/main.user.js
)。
每个插件的发布页网址不同，请参考具体的说明文档。

![](tampermonkey-manual/userscript-dist-page.png)

点击写着 "raw" 的按钮。
如果你已经正确安装了装载 userscript 的浏览器插件，应该会弹出如下界面：

![](tampermonkey-manual/installation-panel.png)

点击安装即可。

安装完成后，确保 userscript 已启用，外挂工具会在访问目标网站时自动激活。
