# 常见问题及答复

1. 问：沙拉查词无法打开，点击地址栏旁的沙拉图标只显示一个白框。  
   答：这样情况很可能是最近升级了浏览器。Chrome 系的浏览器会有一定机率在升级后触发一个存储相关的 bug ，一般重启设备后可以解决。见 [#183](https://github.com/crimx/ext-saladict/issues/183)、[#295](https://github.com/crimx/ext-saladict/issues/295) 和 [#329](https://github.com/crimx/ext-saladict/issues/329)。如果还是不行请新开 issue 反馈。

1. 问：浏览器自动用 Saladict 打开 PDF ，不能使用原生下载或打印。  
   答：可以在 Saladict 设置关闭 PDF 拦截或者将该网站加入 PDF 黑名单。见初次安装时弹出的[注意事项](https://github.com/crimx/ext-saladict/wiki/Instructions)及[使用说明](https://github.com/crimx/ext-saladict/wiki#pdf)。

1. 问：可不可以增加 PDF 编辑类功能，如做笔记、划线标记等。  
   答：PDF 阅读器用的是 [PDF.js](https://mozilla.github.io/pdf.js/) 自带的阅读器，如果需要其它功能可前往该项目反馈。

1. 问：添加生词可不可以加入单词翻译（而不是翻译整句上下文）。  
   答：得到准确的单词翻译需要通过自然语言处理（NPL）引擎分析上下文，目前还不能在扩展中实现。如果随便放一个翻译或者全部释义都放上，那么这个行为是无意义的，Saladcit 的作者没有时间实现无意义的功能。

1. 问：能否让用户自定义添加词典。  
   答：Saladict 的设计是将不同的词典来源用精炼的、统一的、并列的风格显示，代码的架构对这方面做了很大的优化。没有编程能力的用户很难进行添加，且这样的功能使用频率也不会很高，不值得花费大量精力实现；而有编程能力的用户完全可以向这个开源项目提交代码，PR 是非常欢迎的。添加词典的过程已解耦，文档见[这里](https://github.com/crimx/ext-saladict/blob/dev/CONTRIBUTING.md)。

1. 问：能否添加图像识别查词功能。  
   答：此功能花哨大于实用，Saladcit 的作者没有时间实现实用性低的功能。

1. 问：Firefox 浏览器上，点击地址栏旁的沙拉图标，弹出的框过窄，显示不全。  
   答：把沙拉查词的图标从二级菜单中拖出来。

