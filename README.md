# Bulk Delete for Google Photos（Google 相册批量删除，中文版）

**把 Google 相册照片库里的照片批量移到回收站，每分钟约 750 张。免费，没有每日数量限制，数据不出浏览器。**

[![最新版本](https://img.shields.io/github/v/release/rkdawn/bulk-delete-for-google-photos)](https://github.com/rkdawn/bulk-delete-for-google-photos/releases/latest)
[![许可：MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

> 基于 [JasonKrijgsman/bulk-delete-for-google-photos](https://github.com/JasonKrijgsman/bulk-delete-for-google-photos)（MIT）的简体中文版。原项目只提供英文界面，本仓库在原项目基础上增加了简体中文界面，并补全了中文安全词。

[下载最新版扩展包](https://github.com/rkdawn/bulk-delete-for-google-photos/releases/latest/download/bulk-delete-for-google-photos-1.1.0-zh.zip)

---

## 快速开始

1. 下载 [扩展包](https://github.com/rkdawn/bulk-delete-for-google-photos/releases/latest/download/bulk-delete-for-google-photos-1.1.0-zh.zip)，解压。
2. 打开 `chrome://extensions`（Edge 为 `edge://extensions`），开启**开发者模式**，点击**加载已解压的扩展程序**，选解压后的文件夹。
3. 打开 [photos.google.com](https://photos.google.com)。在右下角的面板里，点击**移至回收站**，再点**是，移动它们**。

它只把照片移到回收站。何时清空回收站，由你自己决定。

## 安装

### Chrome、Edge、Brave 等 Chromium 内核浏览器

扩展没有上架 Chrome 应用商店，需要自行加载：

1. 从 [Releases 页面](https://github.com/rkdawn/bulk-delete-for-google-photos/releases/latest) 下载 `bulk-delete-for-google-photos-1.1.0-zh.zip`，解压。
2. 打开 `chrome://extensions`（Edge 为 `edge://extensions`，Brave 为 `brave://extensions`）。
3. 开启**开发者模式**。
4. 点击**加载已解压的扩展程序**，选解压后的文件夹。

扩展的图标在浏览器右上角的“扩展程序”菜单里（拼图图标），可以把它固定到工具栏。在 Google 相册页面点击该图标会显示面板，在其他页面点击会打开 Google 相册。

更新方法：把新 ZIP 解压覆盖到原来的文件夹，然后在扩展管理页面点击该扩展卡片上的刷新按钮。

### Firefox，或安装了用户脚本管理器的浏览器

1. 安装用户脚本管理器，例如 [Tampermonkey](https://www.tampermonkey.net/) 或 [Violentmonkey](https://violentmonkey.github.io/)。
2. 点击 [安装用户脚本](https://github.com/rkdawn/bulk-delete-for-google-photos/releases/latest/download/bulk-delete-for-google-photos.user.js)，管理器会显示脚本并提示安装。
3. 打开 [photos.google.com](https://photos.google.com)，面板出现在右下角。

用户脚本只在 photos.google.com 上运行，不申请任何额外权限（`@grant none`）。扩展和用户脚本二选一，不要同时使用。

在 Chrome、Edge、Brave 中，用户脚本管理器还需要在扩展详情里开启**允许用户脚本**（Chrome 138 及以上；旧版本使用开发者模式）。

### 不安装，直接运行

也可以把 `extension/remover.js` 的内容粘贴到 photos.google.com 页面的浏览器控制台（按 F12，打开 Console）。Chrome 会要求先输入 `allow pasting`。粘贴前请先阅读代码，不要把不信任的代码粘贴到控制台。

## 使用方法

1. 打开 [photos.google.com](https://photos.google.com)，登录要清理的账号。
2. 关闭 Google 的弹窗，例如存储空间提示。
3. 找到右下角的面板。如果之前隐藏了面板，点击右下角的**批量删除**，或点击工具栏上的扩展图标。
4. 核对面板显示的账号，照片将从这个账号中移出。
5. 输入要移动的照片数量，留空表示移动全部照片。
6. 点击**移至回收站**，再点**是，移动它们**。
7. 保持标签页打开并置于前台，直到面板显示已完成。标签页处于后台时工具会暂停，因为浏览器几乎不渲染后台标签页。
8. 要彻底删除照片，请在 Google 相册中打开回收站并自行清空。

运行期间，面板显示已移动的照片数量和速度，标签页标题也会显示数量。结束后，面板显示总数和用时。

**停止**按钮可以安全地结束运行。在批次到达“移至回收站”按钮之前，它会先清除选中状态；如果 Google 已开始移动某一批，它会让这一批完成并计入总数。

如需清理归档中的照片，先打开**归档**页面，再执行同样的操作。

## 它会做什么

- 从照片库或归档页的顶部开始，逐张勾选照片，和你手动操作一样。
- 点击 Google 相册的“移至回收站”按钮并确认，每批最多 250 张。
- 达到设定的数量或没有照片可移动时停止。

## 它绝不会做什么

- **从不清空回收站。** 照片在回收站保留 30 天，期间可以恢复。参见 [Google 帮助](https://support.google.com/photos/answer/6128858)。
- **不在照片库和归档页以外点击任何东西。** 页面或登录账号变化时会停止。
- **从不点击涉及清空回收站或永久删除的按钮，也从不确认这类对话框。** 它能识别约 30 种语言中的这类文字。
- **不向任何地方发送数据，不发起网络请求。** 它只在 photos.google.com 上运行。

## 常见问题

### 能一次删除所有 Google 相册照片吗？

可以。数量框留空，它会把照片库里的所有照片移到回收站，每次最多 250 张，直到没有照片为止。然后打开**归档**页面重复操作。要彻底删除，请在 Google 相册中清空回收站。

### 删除是永久性的吗？

不是。它只把照片移到回收站，从不清空回收站。Google 会把照片保留 30 天，在此期间可以恢复。30 天后，或你手动清空回收站时，照片才会被彻底删除。

### 会同时删除手机里的照片吗？

有可能。在 Google 相册中删除照片时，Google 也会从已开启该账号备份功能的 Android 手机、iPhone 和 iPad 上移除这些照片。参见 [Google 帮助](https://support.google.com/photos/answer/6128858)。如需保留副本，请先用 [Google Takeout](https://takeout.google.com/) 下载照片。

### 它会上传数据或跟踪我吗？

不会。它不发起网络请求，没有任何统计代码，只在你自己的浏览器里点击 photos.google.com 上的按钮，和你手动点击一样。扩展不申请任何权限。

### 真的免费吗？

是的。没有付费版本，也没有每日数量限制。开放源代码，使用 MIT 许可。

### 为什么 Google 相册没有“全部删除”按钮？

Google 没有提供这个功能。在网页上，你可以勾选某一天的照片，或勾选一张后按住 Shift 点击另一张来选择两者之间的所有照片。照片数量很多时，仍然需要大量滚动和点击。这个工具替你完成勾选，每批最多 250 张，并在每批操作前核对 Google 显示的数量。

### 如何释放 Google 存储空间？

Google 相册、Gmail 和 Google 云端硬盘共用 Google 存储空间。要释放照片占用的空间：

1. 用这个工具把照片移到回收站，照片库和归档页都要处理。
2. 在 Google 相册中清空回收站，这一步才会真正删除照片。否则 Google 会在 30 天后删除。
3. 在 [one.google.com/storage](https://one.google.com/storage) 查看存储空间。Google 说明，一次删除大量照片后，可能需要一段时间空间才会释放。

### 为什么每次只删 250 张？

250 是每一批的数量，不是总数上限。数量框留空时，它一批接一批连续处理，直到没有照片为止，不需要重复操作。每批 250 张是一个保守的批次大小：每批操作前都要核对 Google 显示的选中数量，批次越小，核对越可靠。

## 语言

面板的显示语言跟随浏览器语言：浏览器语言列表中有中文时显示中文，否则显示英文。

- 它通过按钮上的文字找到“移至回收站”按钮，认识 30 多种语言中“回收站”的说法，包括“回收站”“垃圾桶”等。
- 它通过 Google 对话框按钮上的内部代码找到确认按钮。
- 如果找不到你所用语言的按钮，它会请你点击一次该按钮，第一批成功后记住它。面板中的**忘记已学习的按钮**可以清除这些记录。

如果你的语言不能正常工作，请[提交问题](https://github.com/rkdawn/bulk-delete-for-google-photos/issues)并说明 Google 相册的界面语言。

## 常见问题排查

| 面板提示或问题 | 处理方法 |
|---|---|
| 面板没有出现 | 刷新页面。如果隐藏了面板，点击右下角的**批量删除**。在 `chrome://extensions` 中确认扩展已开启。使用用户脚本时，确认管理器和脚本都已开启，并查看“安装”一节中关于**允许用户脚本**的说明。 |
| 请先打开 Google 相册的照片库或归档页 | 它只在这两个页面工作。照片库：[photos.google.com](https://photos.google.com)；归档：[photos.google.com/archive](https://photos.google.com/archive)。 |
| 无法识别当前登录的 Google 账号 | 刷新页面后重试。 |
| 请先关闭 Google 相册的弹出窗口 | 关闭弹窗后重试。 |
| 标签页处于后台，已暂停 | 把标签页切回前台，它会自动继续。 |
| 请点击一次“移至回收站”按钮 | 它还不认识你所用语言的这个按钮。点击一次，第一批成功后它会记住。 |
| 无法读取 Google 已选择的照片数量 | 这一批没有移动任何照片。确认没有照片仍处于选中状态，然后[提交问题](https://github.com/rkdawn/bulk-delete-for-google-photos/issues)并说明界面语言。 |
| Google 选中的照片多于计划数量 | 这一批没有移动任何照片。重新开始。 |
| 页面或账号发生了变化 | 它主动停止了。回到照片库或归档页重新开始。 |
| 打开了多个 Google 对话框 | 没有确认任何操作。关闭对话框后重新开始。 |
| 该 Google 对话框涉及清空回收站或永久删除 | 没有确认任何操作，这是有意为之：这个工具从不永久删除。请自己阅读 Google 的对话框，然后[提交问题](https://github.com/rkdawn/bulk-delete-for-google-photos/issues)。 |
| Google 没有移除上一批次的全部照片 | Google 可能暂时限制了操作。稍等片刻后重试。 |
| 其他提示 | 刷新页面后重试。如果再次出现，请提交问题。 |

Google 会不定期改版页面。如果工具不能正常工作，请[提交问题](https://github.com/rkdawn/bulk-delete-for-google-photos/issues)。

### 遇到问题时如何查看日志

面板下方深灰色区域是运行日志，记录了每一步操作，例如 `第 3 批：移动了 250 张，累计 750 张。`。也可以按 F12 打开浏览器控制台（Console），查找以 `[Bulk Delete for Google Photos]` 开头的行。

提交问题时，请一并提供：

- 浏览器及版本
- 安装方式：扩展或用户脚本
- Google 相册的界面语言
- 面板显示的提示和日志内容

**请不要提供你的邮箱地址。** 面板会显示你的账号，日志第一行也包含账号，粘贴前请删除。

## 工作原理

`extension/remover.js` 完成全部工作，包含三个部分：

- **运行器**负责流程：选择一批照片，核对 Google 显示的数量，点击“移至回收站”，确认，然后检查照片是否已移除。
- **页面适配器**通过页面结构查找元素，不依赖 Google 生成的类名，因为类名会随时改变。照片复选框的判断依据是：紧挨着恰好一个照片链接的复选框。所有对 Google 相册元素的点击都经过同一个函数，该函数会拒绝在照片库和归档页以外点击。
- **面板**是右下角的小窗口。

`extension/background.js` 只负责工具栏按钮。在 Google 相册页面，它让面板显示出来；在其他页面，它在新标签页打开 Google 相册。

用户脚本和扩展使用的是同一个 `remover.js`，只是多了一个用户脚本头。

它会核对自己的操作：

- 它只在确认过的页面和账号中点击，任何一项发生变化都会停止。
- 每批操作前读取 Google 显示的选中数量。读不到数量，或数量多于计划数量时，它会清除选中状态并停止。
- 它只确认满足以下条件的对话框：在 1.5 秒内是唯一新出现的对话框，并且同时带有 Google 的确认代码和取消代码。
- 确认后，选中状态必须消失。然后照片库顶部必须重新显示照片，且其中不能有刚处理的那一批。
- 它从不点击某一天的“全选”框，因为一次点击就可能选中几百张照片。

## 开发

扩展没有构建步骤，`extension` 文件夹就是成品。

```
npm test
```

这会运行单元测试，并在装有 Chrome 时用无头浏览器对 `test/fixture/photos.html` 进行端到端测试。该页面复制了 Google 相册照片库页面的结构。没有 Chrome 时，通过 `CHROME_PATH` 指定浏览器路径。

`userscript/` 中的用户脚本由 `extension/remover.js` 和 manifest 中的版本生成。修改任一文件后，重新生成并提交：

```
npm run build:userscript
```

提交的用户脚本与生成结果不一致时，测试会失败。

重新绘制图标：`python scripts/make-icons.py`。

## 与 Google 无关

Google Photos 是 Google LLC 的商标。本项目与 Google 没有关联，也未获得 Google 的认可或赞助。

## 许可

[MIT](LICENSE)