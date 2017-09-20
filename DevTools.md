# DevTools

## Visual Studio Code

推荐使用 [Visual Studio Code](https://github.com/Microsoft/vscode) 来进行开发

### 所需插件

- JavaScript Standard Style

### 全局设置

使用 <kbd>⌘</kbd> + <kbd>,</kbd> 打开 VSCode 设置页面，添加如下配置：

```json
"standard.autoFixOnSave": true,
"standard.usePackageJson": true,
"files.associations": {
  "*.wxss": "css",
  "*.wxml": "html"
 }
```