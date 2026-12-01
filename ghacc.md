# GitHub 加速（ghacc）· 安卓 · 给打不开 GitHub 的手机用

**一句话**：贴一个 GitHub 链接，它把手机能装的包取下来、下完拉起安装；下之前先说清「这是什么软件、谁做的、有什么风险、怎么装」。

- 当前版本：**0.5（versionCode 5）**
- 安装包：`ghacc-v0.5.apk`（约 105 KB）
- 介绍视频：https://www.bilibili.com/video/BV1bz1RzNEuQ
- 平台：Android 7.0+（minSdk 24）

## 它不做什么

不装 VPN、不改系统代理、不起后台服务。它只在自己的窗口里干活，手机上别的 App 完全不受影响。

## 怎么下

```
https://github.com/WAZGZGWS/-/raw/main/ghacc-v0.5.apk
```

GitHub 打不开就用镜像（同一个包）：

```
https://gh-proxy.com/https://github.com/WAZGZGWS/-/raw/main/ghacc-v0.5.apk
```

## 更新机制（0.5 起自带）

App 自己会查新版：清单就是这个仓库根上的 `ghacc-update.json`。

- 启动时查一次（6 小时内最多一次），首页底部「检查更新」随时可手动查
- 有新版先弹窗问你，点了才下
- 下完先算 **sha256** 跟清单对比，对不上就丢弃不装
- 弹窗里可以「跳过这版」，以后不再提醒（手动查仍会提示）

清单格式：

```json
{
  "versionCode": 5,
  "versionName": "0.5",
  "url": "https://github.com/WAZGZGWS/-/raw/main/ghacc-v0.5.apk",
  "sha256": "<安装包的 sha256>",
  "size": 107366,
  "changelog": "这一版改了什么"
}
```

默认清单地址是 `https://raw.githubusercontent.com/WAZGZGWS/-/main/ghacc-update.json`（国内会先走镜像）。
想指向自己的源：长按首页左下角那行「D己工作室 · v…」，填地址，留空恢复默认。

## 给开源作者的说明

这个工具不写一行代码、不改任何人的包，只是把 GitHub 上的安装包转给打不开的人，并把作者的说明翻成中文（翻不出来就说翻不出来）。

如果你不希望自己的作品被收录：软件里有「开源者禁用通道」，填仓库链接即可下架，已下载的包也会一并删掉。

## 签名

release 签名（`release.keystore`）。从 0.4 起用的是同一把钥匙，可以直接覆盖安装。

## 开发者

D己工作室
