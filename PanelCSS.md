# 面板自定义样式

自 v6.27.0 开始 Saladict 支持自定义面板样式，方便配合其它色系。

有能力写 CSS 的欢迎分享更多例子帮助大家。

1. 简单的全黑色

   ```css
   .saladict-DictPanel .panel-DictContainer,
   .saladict-DictPanel .panel-DictItem_Header {
     background: black;
   }
   .saladict-DictPanel .panel-DictItem_Header::after {
     display: none;
   }
   ```