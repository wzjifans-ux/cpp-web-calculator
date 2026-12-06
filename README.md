# C++ 网页计算器

这是一个使用 C++ 生成 HTML、CSS 和 JavaScript 的网页计算器。网页完全在浏览器本地运行，不收集数据，也不需要服务器或数据库。

## 在线使用

打开 [C++ 网页计算器](https://wzjifans-ux.github.io/cpp-web-calculator/) 即可使用。

## 功能

- 鼠标和键盘输入
- 加、减、乘、除
- 小数、百分号和正负号
- 退格与清零
- 适配桌面和手机屏幕

## 运行 C++ 生成器

```powershell
g++ source/html_calculator_generator.cpp -o calculator-generator.exe
.\calculator-generator.exe
```

生成器会在当前目录创建 `calculator.html`。仓库根目录的 `index.html` 是已生成并用于 GitHub Pages 发布的网页版本。

## 发布

本仓库通过 GitHub Pages 从 `main` 分支根目录发布，入口文件为 `index.html`。
