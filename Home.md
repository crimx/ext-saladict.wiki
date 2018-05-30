# Saladict 沙拉查词 - 划词翻译食用方式

[Chrome 商店](https://chrome.google.com/webstore/detail/cdonnmffkdaoajfknoeeecmchibpmkmg)/[Firefox 商店](https://addons.mozilla.org/firefox/addon/ext-saladict/)/[直接下载](https://github.com/crimx/crx-saladict/releases)。其他来源请对比扩展 id `cdonnmffkdaoajfknoeeecmchibpmkmg` 以防篡改。

功能一览：

- [多词典支持](#dicts)
- [支持四种划词方式，支持 iframe 划词](#mode)
- [支持谷歌和有道分级网页翻译](#page-trans)
- [查词面板可钉住可拖动可输入](#pin)
- [支持自动发音](#autopron)
- [支持添加生词与记录查词历史](#search-history)
- [支持 PDF 划词](#pdf)
- [各个词典面板支持个性化调整](#dict-settings)
- [三按 ctrl 快速查词](#triple-ctrl)
- [支持 Vimium 全键盘操作](#vimium)
- [点击图标快速查词](#popup-icon)
- [查词结果支持导出图片](#save-img)
- [可显示当前页面二维码](#qrcode)
- [右键并支持更多词典页面直达](#context-menus)
- [支持开发](#reward)


<h2 id="open-setting">打开扩展选项</h2>

入口：

1. 右击右上方地址栏旁的图标，可看到选项。
2. 扩展管理页面，找到“沙拉查词”，可看到“选项”。

<h2 id="dicts">多词典支持</h2>

高度[可配置](#dict-settings)的多词典支持是本扩展的一个亮点，个人按需配置可以加快查询速度以及提升阅读效率。词典接口一般很稳定，但长时间下来难免会遇到不兼容的更新，如有发现请及时[反馈](https://github.com/crimx/crx-saladict/issues)。

查词面板绿色任务栏上的菜单图标可查看词典目录，快速跳转  
![taskbar](images/taskbar.png)


<h2 id="mode">支持四种划词方式，支持 iframe 划词</h2>

多种查词方式覆盖了大多数用户的习惯，创新的 iframe 划词可以支持各种大小的第三方页面。

- [打开扩展选项](#open-setting)。
- “**查词模式**”选择查词模式。
- 当用鼠标在网页上选择了一段文本
  - “**显示图标**”会先在鼠标附近显示一个图标，鼠标移上去后才显示词典面板；
  - “**直接搜索**”则不显示图标，直接显示词典面板；
  - “**双击搜索**”双击选择文本之后直接显示词典面板；
    - 选择“双击搜索”之后会出现新的框可以调整双击的间隔时长，以适应不同人的按键速度；
  - “**按住 Ctrl**”在选择文本时需同时按住 `Ctrl` 或者 `Command ⌘` 键才显示词典面板。

查词面板钉住后可另外配置查词模式。


<h2 id="page-trans">支持谷歌和有道分级网页翻译</h2>

![youdao page translation](images/youdao-page.gif)

入口：

1. 右击右上方地址栏旁的图标，可看到选项；
2. 在[右键菜单设置]里添加了，则可以在右键中使用。


<h2 id="pin">查词面板可钉住可拖动可输入</h2>

![pin panel](images/pin6.gif)

点击查词面板绿色任务栏上的“图钉”图标即可“钉住”面板，面板不会消失，除非点击面板的“**×**”按钮。

任务栏中间的空白部分按住可以拖动面板。

钉住之后可设置三种查词模式，参考[查词模式](#mode)。


<h2 id="autopron">支持自动发音</h2>

- [打开扩展选项](#open-setting)；
- 分别选择中英文自动发音；
- 英文会有英美音偏好选项，支持的词典会优先选择该口音。


<h2 id="search-history">支持添加生词与记录查词历史</h2>

本扩展支持添加生词与记录查词历史，并提供管理页面。

![screen-notebook](images/screen-notebook.png)

注意记录不同步，使用系统清理工具可能会将记录一并清除，故请定期导出文件。

入口：

1. 查词面板绿色任务栏上的心型图标和时间图标，左击笔记本添加生词，右击进入生词本页面；  
   ![taskbar](images/taskbar.png)
2. 右击右上方地址栏旁的图标，可看到相应选项。

Saladict 6 中，点击心型图标后会并列显示查词面板和编辑面板，以便输入恰当的翻译结果。

![notebook](images/notebook6.gif)

导出记录时可修改导出模板，使用替换符代表生成的内容。导入 ANKI 推荐使用反引号 `` ` `` 作为分隔符。

<h2 id="pdf">支持 PDF 划词</h2>

因安全原因，扩展访问不了 Chrome 的 PDF 插件，但得益于 [pdf.js](https://github.com/mozilla/pdf.js)，扩展现自带了一个 PDF 阅读器。

默认会让本扩展打开所有 PDF 链接（包括本地路径，如果勾选了“[允许访问文件网址](https://github.com/crimx/crx-saladict/wiki/images/ext-setting.png)”），可在[设置](#open-setting)中关闭。

注意：如果 PDF 是扫描的或者是其它图片类型，里面没有文字的都不能划译。

其它入口：

1. 右击右上方地址栏旁的图标，可看到选项。
  - 如果当前页面是 PDF 链接，扩展会加载当前 PDF 链接。
  - 否则打开默认 PDF 页面。
2. 右键点击网页上的任意链接会看到“**打开为 PDF**”选项（选项可能会归进“**沙拉查词**”中）。
3. 打开 PDF 页面后顶部有按钮可以打开本地 PDF 。


<h2 id="dict-settings">各个词典面板支持个性化调整</h2>

- [打开扩展选项](#open-setting)；
- 在“**词典设置**”配置词典
  - 配置结果会在右方实时显示；
  - “**添加**”按钮可以增加其它支持的词典；
  - **拖动词典**可以排序；
  - 点击每个词典可展开配置选项
    - “**默认展开**”关闭的词典不会自动开始搜索，需要手动展开才会搜索。适合一些不常用但又必须的词典，以加快加载速度，以及查询频率有限制的词典（《双语例句》）；
    - “**查中（英）文时显示**”可以配置词典仅在划词包含某种语言的情况下显示，节省空间和加快速度；
    - “**默认高度**”为词典展示的初始高度，如果词典结果比此高度要长，会先显示默认高度，同时下部会有下箭头按钮展开全部结果；如果结果长度比此高度要短则按结果长度显示。此选项针对优化显示多词典结果设计，对于不喜欢点两遍展开的朋友只需将值调得非常大就可以；
    - 余下的选项因词典而异，按需配置。


<h2 id="triple-ctrl">三按 ctrl 快速查词</h2>

三按 ctrl 即可跳出查词面板，自动获取剪贴板数据，按下回车即可搜索。

- [打开扩展选项](#open-setting)；
- “**快捷查词**”配置快捷查词
  - 可选择预先加载的来源，“**剪贴板**”、“**页面划词**”从当前页面上获取单词或者“**无**”不预载；
  - 开启“**自动查词**”面板将会在出现后马上开始查词；
  - “**出现位置**”可配置 9 个方位。

<h2 id="vimium">支持 Vimium 全键盘操作</h2>

Saladict 6 兼容 Vimium ，可以使用快捷键浏览词典。高级使用还可以结合 Vimium 的 Visual Mode 和 Saladict 的 [快速查词](#triple-ctrl)。

![Vimium](images/screen-vimium.png)

<h2 id="popup-icon">点击图标快速查词</h2>

因安全问题，chrome 会限制扩展访问一些页面，比如 chrome 商店、其它扩展页面……

在不能享受划词翻译支持的页面也可以点击右上方地址栏旁的图标打开查词面板，事先复制文字可以快速查词。

- [打开扩展选项](#open-setting)；
- “**右上弹框**”配置图标快速查词
  - 可选择预先加载的来源，“**剪贴板**”、“**页面划词**”从当前页面上获取单词或者“**无**”不预载；
  - 开启“**自动查词**”面板将会在出现后马上开始查词；


<h2 id="save-img">查词结果支持导出图片</h2>

点击查词面板绿色任务栏上的“分享”图标可以将结果生成图片，点击图片可以下载。

![taskbar](images/taskbar.png)

收起词典结果即可在导出图片时隐藏该词典。


<h2 id="qrcode">可显示当前页面二维码</h2>

查看当前页面链接的二维码。

点击右上方地址栏旁的图标打开查词面板，在最下方可看到二维码图标，鼠标移上去即可显示。


<h2 id="context-menus">右键并支持更多词典页面直达</h2>

在设置页面可配置右键菜单，选择文字之后右击既可调整各个词典。


<h2 id="reward">支持开发</h2>

用爽了欢迎按上方的 ★Star 以及在[谷歌商店](https://chrome.google.com/webstore/detail/cdonnmffkdaoajfknoeeecmchibpmkmg/reviews)留好评。开发不易，懒癌晚期的作者身残志坚，以惊人的毅力克服病魔贡献代码，真是闻者伤心听者落泪。献出一份爱心，挽救一条生命。为保持本项目持久生命力，请给作者打赏杯咖啡 :coffee: ：

<div align="center">
  <img width="250" height="250" src="images/wechat.png">
  <img width="250" height="250" src="images/alipay.png">
</div>
