# 面板自定义样式

自 v6.27.0 开始 Saladict 支持自定义面板样式，方便配合其它色系。

复制代码到「设置 -> 查词面板 -> 自定义查词面板样式」即可。

有能力写 CSS 的欢迎前往上方的 [Discussions](https://github.com/crimx/ext-saladict/discussions/categories/theme-%E4%B8%BB%E9%A2%98) 分享更多的例子帮助大家。

## 修改全局色系（注意沙拉查词自带黑暗模式开关）

```css
.dictPanel-Root {
  --color-brand: #218c74 !important;
  --color-background: #222 !important;
  --color-rgb-background: 34, 34, 34 !important;
  --color-font: #ddd !important;
  --color-divider: #4d4748 !important;
}
```

## 修改工具栏颜色

```css
.menuBar {
  background-color: #333;
}
```