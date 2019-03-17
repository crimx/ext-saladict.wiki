# 面板自定义样式

自 v6.27.0 开始 Saladict 支持自定义面板样式，方便配合其它色系。

复制代码到「设置 -> 查词面板 -> 自定义查词面板样式」即可。

有能力写 CSS 的欢迎分享更多例子帮助大家。

## 简单的全黑色

```css
.saladict-DictPanel .panel-DictContainer,
.saladict-DictPanel .panel-DictItem_Header {
  background: black;
}
.saladict-DictPanel .panel-DictItem_Header::after {
  display: none;
}
.saladict-DictPanel .panel-DictItem_FoldMask {
  opacity: 0.1;
}
.saladict-DictPanel  .panel-MtaBox textarea {
  background: black;
  color: #777;
}
.saladict-DictPanel  .panel-MtaBoxBtn_Arrow {
  fill: #fff;
}
```