# PM Steward

安装包和自动更新都放在这个仓库的 Releases。

## 第一次安装

1. 打开 [Releases](https://github.com/dusahdku/pm-steward/releases/latest)
2. 下载 zip
3. 把 `PM Steward.app` 拖到「应用程序」
4. 若提示已损坏，在终端执行：

```
xattr -cr /Applications/PM\ Steward.app
codesign --force --deep --sign - /Applications/PM\ Steward.app
```

## 以后更新

打开应用，到「设置 → 更新」，点「检查更新」，有新版本再点「下载并安装」。
