配置文件有个特点：改错一个逗号，整个软件可能起不来。改之前先备份，这是用血泪换来的经验，免费送给你。
> 冷知识：`.html` 和 `.htm` 是同一种文件，htm 是三字母后缀时代的产物。现在新网站几乎都用 html，老网站的 htm 是时代的眼泪。
> 冷知识：JSON 的全名是 JavaScript Object Notation，但它早就独立了，几乎所有语言都能读写，成了数据交换的普通话。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.html` | 网页文件 | 浏览器；互联网的基本砖块 |
| `.htm` | 老式写法的网页文件 | 浏览器；和 html 没区别 |
| `.css` | 网页样式表，管颜色排版 | 浏览器、编辑器；和 html 搭档 |
| `.scss` | Sass 样式源文件 | 编译成 css；写样式的高级写法 |
| `.less` | Less 样式源文件 | 编译成 css；scss 的同类竞品 |
| `.json` | 结构化数据/配置文件 | 编辑器、程序读取；逗号和引号别写错 |
| `.jsonc` | 带注释的 JSON | VS Code 设置常用；标准 json 不许写注释 |
| `.xml` | 标记语言数据文件 | 编辑器、程序读取；Office 新格式内部就是它 |
| `.yaml` | 缩进式配置文件 | 程序读取；空格缩进错一位就报错 |
| `.yml` | 和 .yaml 同一种格式 | 同上；简写版 |
| `.toml` | 清爽的配置文件格式 | 程序读取；Rust 的 Cargo 在用 |
| `.ini` | 老牌配置文件 | 记事本；[小节] 加键值对，简单粗暴 |
| `.cfg` | 配置文件，通用名 | 记事本、程序读取；具体格式看软件 |
| `.conf` | 配置文件，Linux 常见 | 文本编辑器；服务器软件的设置都在这 |
| `.env` | 环境变量文件，常含密钥 | 程序读取；千万别上传到公开仓库 |
| `.plist` | 苹果的配置文件 | Mac、Xcode；应用设置和权限声明 |

#### 配置文件长什么样

同一份设置，四种写法，你感受一下风格差异：

```json
{ "theme": "dark", "fontSize": 14 }
```

```yaml
theme: dark
fontSize: 14
```

```toml
theme = "dark"
fontSize = 14
```

```ini
[ui]
theme=dark
fontSize=14
```

json 严谨但不许写注释，yaml 清爽但怕缩进，toml 介于两者之间，ini 最老最简单。改配置前备份，这句话我再说一遍。

![Ubuntu 24.04 的文件管理器，显示后缀名是认清文件类型的第一步](https://upload.wikimedia.org/wikipedia/commons/a/af/Ubuntu_24.04_LTS_Nautilus_46.0_light_theme_-_English.png)

*Ubuntu 24.04 的文件管理器，显示后缀名是认清文件类型的第一步（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:Ubuntu_24.04_LTS_Nautilus_46.0_light_theme_-_English.png)）*


## 字体：一个文件，一整套字

字体文件装的不是图片，而是一套「画字的方法」：每个字的轮廓曲线、字距、连字规则都在里面。所以字体能任意放大不糊，和 `.svg` 一个原理。

提醒一句版权：很多好看的字体是收费的，个人用和商用是两回事。做海报、做视频字幕前，确认一下字体授权，免费可商用的字体现在很多，没必要冒险。
> 冷知识：`.ttf` 的 TrueType 是苹果和微软在 1991 年联手推的，当年是为了对抗 Adobe 的 Type 1 字体垄断。三十多年后它成了绝对主流。
> 冷知识：一个中文字体文件动辄十几 MB，因为要装下几万个汉字轮廓；英文字体通常只有几百 KB。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.ttf` | TrueType 字体，最通用 | 双击安装；Windows/Mac 都认 |
| `.otf` | OpenType 字体，功能更全 | 双击安装；设计软件偏爱它 |
| `.woff` | 网页专用字体 | 浏览器加载；网站图标字体常用 |
| `.woff2` | woff 的升级版，体积更小 | 浏览器加载；现在网页字体的主流 |
| `.ttc` | 字体合集，一个文件多套字 | 双击安装；微软雅黑等系统字体常用 |

#### 装字体的小提醒

双击 `.ttf` 点安装就行。但装太多字体会让某些软件启动变慢，设计师的字体管理器就是干这个的：要用时启用，不用时禁用。普通用户装十几套常用字体足够了。

## 电子书：把书装进口袋

电子书格式分两派：流式派（`.epub`、`.mobi`）文字能随屏幕大小重新排版，手机上看舒服；版式派（`.pdf`，前面见过）页面定死，适合教材和扫描书。

买电子书前先看生态：Kindle 认 `.azw3`，多看/微信读书认 `.epub`，买错格式转起来很麻烦，还可能有版权保护转不了。
> 冷知识：`.epub` 本质也是 zip 包，里面是 HTML 网页。电子书其实就是一个打包好的小网站，这个冷知识很多人第一次听都不信。
> 冷知识：`.chm` 是微软的帮助文件格式，零几年电脑书的光盘里全是它，打开就是一本带目录的电子书。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.epub` | 最通用的电子书格式 | 微信读书、多看、Apple Books；能改字号重排 |
| `.mobi` | 老 Kindle 电子书格式 | Kindle、Calibre；已被 azw3 取代 |
| `.azw` | 亚马逊电子书格式 | Kindle；带版权保护 |
| `.azw3` | 亚马逊新版电子书格式 | Kindle；排版比 mobi 好 |
| `.fb2` | 俄罗斯流行的电子书格式 | FBReader 等；国内少见 |
| `.cbz` | 漫画压缩包，其实是 zip | 漫画阅读器；一页一张图打包 |
| `.cbr` | 漫画包，rar 版本 | 漫画阅读器；和 cbz 同理 |
| `.chm` | 微软帮助文件，老电子书 | Windows 自带；电脑教程光盘的标配 |
| `.djvu` | 扫描书专用格式 | DjVu 阅读器；扫描版教材常见 |

#### 漫画为什么是 cbz

`.cbz` 改名成 `.zip` 解开，里面是一页页图片按顺序排好。电子书和漫画的格式，本质上都是「打包好的图文」，和 docx、epub 一个思路：**现代文件格式，十个有八个是 zip**。

![一盒约 80 张 5.25 英寸软盘，容量还不如旁边一支 U 盘的零头](https://upload.wikimedia.org/wikipedia/commons/c/cc/Box_of_floppy_disks_and_USB_memory_stick.jpg)

*一盒约 80 张 5.25 英寸软盘，容量还不如旁边一支 U 盘的零头（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:Box_of_floppy_disks_and_USB_memory_stick.jpg)）*


## 磁盘镜像：把一整块盘复制成文件

镜像文件是「整盘克隆」：`.iso` 克隆一张光盘，`.vmdk` 克隆一块虚拟硬盘。装系统、装虚拟机、备份整盘，都离不开它们。

它们通常很大，下载前确认空间；来源更要确认，系统镜像请去官网下，改过的镜像可能被塞了东西，这是真出过事的。
> 冷知识：`.iso` 的名字来自 ISO 9660 光盘文件系统标准。刻录软件把光盘逐扇区读出来，就成了 iso。
> 冷知识：虚拟机磁盘（`.vmdk`、`.qcow2`）有个神奇特性叫快照：拍个快照，之后怎么折腾都能一键回到拍照那一刻，装软件试错的神器。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.iso` | 光盘镜像，装系统常用 | 虚拟光驱、Ventoy、刻录软件 |
| `.img` | 通用磁盘镜像 | 写盘工具；树莓派系统、软盘镜像都用它 |
| `.vmdk` | VMware 虚拟机硬盘 | VMware；虚拟机的 C 盘就是它 |
| `.vdi` | VirtualBox 虚拟机硬盘 | VirtualBox；和 vmdk 同定位 |
| `.vhd` | 微软虚拟硬盘，老格式 | Hyper-V、Windows 挂载；上限 2TB |
| `.vhdx` | 微软新版虚拟硬盘 | Hyper-V；上限更大更抗断电 |
| `.qcow2` | QEMU/KVM 虚拟硬盘 | Linux 虚拟化；支持快照，云服务器常用 |
| `.wim` | Windows 系统映像 | Windows 安装程序；系统安装包的核心 |
| `.esd` | 压缩版 Windows 映像 | Windows 安装程序；比 wim 更小 |

#### 装系统为什么用 iso

iso 是光盘的完整克隆，里面有引导信息，所以能拿来装系统。把 iso 写进 U 盘（用 Ventoy 或 Rufus），U 盘就变成安装盘。注意写盘会清空 U 盘，先备份里面的文件。

![一块 3.5 英寸台式机机械硬盘，你的所有文件后缀最终都躺在它里面](https://upload.wikimedia.org/wikipedia/commons/9/97/35-Desktop-Hard-Drive.jpg)

*一块 3.5 英寸台式机机械硬盘，你的所有文件后缀最终都躺在它里面（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:35-Desktop-Hard-Drive.jpg)）*


## 数据库与数据：程序的记忆

数据库文件是程序存数据的地方：聊天记录、游戏存档、浏览器历史，背后多半是 `.db` 或 `.sqlite`。SQLite 尤其神奇，整个数据库就是一个文件，手机里几十个应用都在用它，你却从没见过它的界面。

数据科学那一组（`.parquet`、`.h5`）是给分析用的，特点是列式存储：只读一列数据时不用扫全表，查得飞快。
> 冷知识：SQLite 是全世界部署最广的数据库，你的手机、浏览器、飞机上的娱乐系统里都有它，而且它只有一个文件，不需要服务器。
> 冷知识：`.csv` 虽然简单，但它没有类型概念，Excel 打开时还会自作主张把 001 变成 1、把长数字变成科学计数法，坑过无数人。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.db` | 通用数据库文件，多半是 SQLite | DB Browser for SQLite；应用数据常见 |
| `.sqlite` | SQLite 数据库 | DB Browser、程序读取；单文件数据库 |
| `.sqlite3` | SQLite 数据库，写全版 | 同上；和 .sqlite 没区别 |
| `.mdb` | 老 Access 数据库 | Microsoft Access；企业老系统遗留 |
| `.accdb` | 新版 Access 数据库 | Microsoft Access；mdb 的继任者 |
| `.dump` | 数据库导出备份 | 导入工具恢复；搬家和备份用 |
| `.parquet` | 列式数据文件，大数据常用 | Python pandas、Spark；查一列特别快 |
| `.h5` | HDF5 科学数据文件 | Python h5py；装实验数据和模型权重 |

## 设计源文件：改图的命根子

设计源文件保存的是「可编辑状态」：图层、路径、字体、链接图。导出图是给人看的，源文件是给人改的。找设计师要文件时，记得源文件和成品图一起要，只拿到一张 jpg，后续改个字都得重做。

这一组软件绑定很强，`.sketch` 只能在 Mac 上开，`.fig` 离开 Figma 基本没用。跨团队协作前先对齐工具，省得文件到了打不开。
> 冷知识：`.psd` 文件能大到几个 GB，因为它把每个图层、每一步蒙版都存着。设计师的硬盘就是被源文件吃掉的。
> 冷知识：`.dwg` 是 AutoCAD 的图纸格式，1982 年就有了，建筑和机械行业四十多年没换过它。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.sketch` | Sketch 界面设计源文件 | Mac 版 Sketch；UI 设计的老主力 |
| `.fig` | Figma 设计文件 | Figma 导入；现在 UI 协作的主流 |
| `.xd` | Adobe XD 源文件 | Adobe XD；已被 Figma 抢了风头 |
| `.indd` | InDesign 排版源文件 | InDesign；杂志书籍排版 |
| `.cdr` | CorelDRAW 矢量源文件 | CorelDRAW；广告印刷店常见 |
| `.sai` | SAI 绘画源文件 | PaintTool SAI；插画师的轻量选择 |
| `.clip` | Clip Studio Paint 源文件 | CSP；漫画插画圈主力 |
| `.procreate` | Procreate 绘画文件 | iPad Procreate；带绘画回放记录 |
| `.afphoto` | Affinity Photo 源文件 | Affinity Photo；psd 的平价替代 |
| `.afdesign` | Affinity Designer 源文件 | Affinity Designer；ai 的平价替代 |
| `.dwg` | AutoCAD 图纸 | AutoCAD；建筑机械的通用语 |
| `.dxf` | CAD 交换格式 | AutoCAD 等；不同 CAD 软件互转用 |
| `.blend` | Blender 三维源文件 | Blender；免费开源，上一篇文章的主角 |

#### 源文件和成品图，两个都要

再强调一次协作礼仪：交付时源文件（`.psd`、`.fig`、`.blend`）和成品图（`.png`、`.jpg`）一起给。只给成品图，下次改一个字都要重做；只给源文件，对方没软件打不开。两个都给，皆大欢喜。

## 3D、游戏与存档：快乐的后缀

游戏文件分三类：模型（`.obj`、`.fbx`）、资源包（`.pak`、`.wad`）和存档（`.sav`）。存档最珍贵，换电脑、重装系统前先备份它，几十小时的进度就这一个文件。

模拟器 ROM 的后缀就是主机名缩写：`.nes` 是红白机，`.gba` 是 Game Boy Advance。玩老游戏请支持正版渠道，怀旧不等于白拿。
> 冷知识：`.wad` 是《毁灭战士》的资源包格式，WAD 是 Where's All the Data 的缩写——「数据都在哪呢」，程序员的幽默感从 1993 年就开始了。
> 冷知识：`.stl` 是 3D 打印的通用格式，1987 年为光固化打印机设计，存的是一堆小三角面片。