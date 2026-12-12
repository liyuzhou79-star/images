
# 一个点后面的世界：211 个常见文件后缀，一次认全

我先问你一个问题：你的手机和电脑里，现在躺着多少种文件？照片、文档、压缩包、安装包、游戏存档……它们名字最后那个点后面的几个字母，叫**文件后缀**，也叫扩展名。它是文件递给系统的名片：*我是什么，请用对应的软件打开我。*

这篇文章是我写过最长的一篇。我把日常能遇到的后缀按大类排好，一共 211 条（.key 和 .ts 各有两个不同身份，算两次），每个都讲清三件事：**它是什么、用什么打开、有什么坑**。你可以从头读，也可以收藏起来当字典查——遇到不认识的后缀，Ctrl+F 搜一下就行。

> **站外链接声明**：这篇文章里有不少指向站外网站的链接（维基百科、各软件官网之类），链接文字后面带 ↗ 的就是站外的。点过去就离开图寻博客了，站外页面写了什么、下载了什么，由对方网站负责，请你自己判断。下载软件请认准官网，别在来路不明的下载站下东西，这条我会在文里反复念叨。

## 先说清三件大事

### 第一，后缀只是名片，不是身份证

后缀可以随便改。把 `照片.jpg` 改名成 `照片.txt`，它不会变成文本，只是系统会拿记事本去开它，然后给你看一屏乱码。**文件到底是什么，看的是内容开头几个字节（行话叫文件头/魔数），不是后缀。**这也是为什么有些「改后缀骗局」能得逞：`发票.pdf.exe` 在隐藏后缀的电脑上只显示 `发票.pdf`，你以为是文档，双击运行的却是程序。

### 第二，打开「显示文件扩展名」

这是我建议每个 Windows 用户做的第一件事：

1. 打开任意文件夹
2. 点顶部的「查看」
3. 勾选「文件扩展名」（Win11 在「查看 → 显示 → 文件扩展名」）

从此每个文件的真名都露出来，`照片.jpg.exe` 这种把戏当场现形。安卓手机在文件管理器设置里也有类似选项，找找「显示扩展名」。

### 第三，认后缀的万能顺序

遇到不认识的文件，按这个顺序来：

- [ ] 先看后缀，在本文里搜一下
- [ ] 再看来源：谁发的、从哪下的，心里有数吗
- [ ] 可执行类（`.exe`、`.bat`、`.scr` 等）来路不明直接删
- [ ] 实在要打开，先扔给 VLC（媒体类）或 7-Zip（包类）试试
- [ ] 还不行，搜「后缀 + 打开方式」，认准官网和维基百科 ↗

![Kubuntu 的 Dolphin 文件管理器，文件夹和文件的图标一目了然](https://upload.wikimedia.org/wikipedia/commons/8/83/Kubuntu_23.10_with_Dolphin_file_manager_Kubuntu_theme_-_English.png)

*Kubuntu 的 Dolphin 文件管理器，文件夹和文件的图标一目了然（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:Kubuntu_23.10_with_Dolphin_file_manager_Kubuntu_theme_-_English.png)）*


---

## 文档与办公：每天打交道的那一堆

先从最日常的开始。你交作业、发简历、做表格、放幻灯片，碰到的基本都是这一组。它们看起来人畜无害，但有个大坑：**同名不同命**。比如 `.doc` 和 `.docx` 只差一个字母，内部结构却完全是两代人；`.xls` 里能藏宏，`.xlsx` 默认不让宏进门。认识后缀的第一课，就是别被长得像的骗了。

这一组还有个共同点：它们大多是「容器」。新版 Office 文件本质上是一个 zip 压缩包，里面装着 XML 和图片，不信你可以把 `.docx` 改名成 `.zip` 再解开看看——当然，先复制一份再折腾，别拿毕业论文做实验。
> 冷知识：`.docx`、`.xlsx`、`.pptx` 后面那个 x，代表它们用的是 XML 格式。把文件改名成 `.zip` 解压，里面是一堆 `.xml` 文件，图片也原样躺在里面。
> 冷知识：PDF 的全名是 Portable Document Format，1993 年就有了。它设计目标是「在哪台电脑上打开都长一个样」，所以才成了交文件、打印店的通用货币。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.doc` | 老版 Word 文档，2003 年及以前的格式 | Word、WPS 都能开；二进制老格式，兼容性偶尔抽风 |
| `.docx` | 新版 Word 文档，2007 年起的主流格式 | Word、WPS、LibreOffice；本质是 zip 包，体积更小 |
| `.xls` | 老版 Excel 表格 | Excel、WPS；能带宏，来路不明的别乱开 |
| `.xlsx` | 新版 Excel 表格 | Excel、WPS；默认不能存宏，相对安全一点 |
| `.xlsm` | 带宏的 Excel 表格 | Excel；宏能自动干活也能干坏事，只开可信来源的 |
| `.ppt` | 老版 PowerPoint 幻灯片 | PowerPoint、WPS；老机器放映常见 |
| `.pptx` | 新版 PowerPoint 幻灯片 | PowerPoint、WPS、Keynote 也能导入 |
| `.pdf` | 便携式文档，排版定死不变样 | 浏览器、Adobe Acrobat、WPS；交作业打印首选 |
| `.txt` | 纯文本，什么格式都没有 | 记事本、任何编辑器；最小最耐放，几十年后还能开 |
| `.rtf` | 富文本，能带粗体颜色等简单排版 | Word、写字板；跨软件传带格式文字的老办法 |
| `.odt` | OpenDocument 文字文档 | LibreOffice、WPS；开源办公套件的亲儿子 |
| `.ods` | OpenDocument 电子表格 | LibreOffice；和 .xlsx 互转基本没问题 |
| `.odp` | OpenDocument 演示文稿 | LibreOffice Impress；开源版 PPT |
| `.csv` | 逗号分隔的表格数据，纯文本 | Excel、记事本、Python；数据交换的通用语 |
| `.tsv` | 制表符分隔的表格数据 | Excel、编辑器；和 csv 是兄弟，分隔符不同 |
| `.md` | Markdown 标记文本，就是本文的写法 | Typora、VS Code、记事本；博客和 GitHub 的宠儿 |
| `.tex` | LaTeX 排版源文件 | TeX Live、Overleaf；论文公式排版的神器 |
| `.pages` | 苹果 Pages 文档 | Mac/iPhone 的 Pages；发给 Windows 用户前请导出 PDF |
| `.numbers` | 苹果 Numbers 表格 | Mac/iPhone 的 Numbers；同理，跨平台先导出 |
| `.key` | 苹果 Keynote 演示文稿 | Keynote；动画效果好，Windows 上打不开原文件 |
| `.ofd` | 国产版式文档，电子发票常用 | OFD 阅读器、WPS；中国自主的 PDF 同类 |

#### 容易混的：.doc 和 .docx，.xls 和 .xlsx

老格式是二进制一整块，新格式是 zip 包里装 XML。实际影响有三条：一是新格式体积小、损坏了还能抢救出一部分；二是老格式能带宏病毒，新格式默认把宏关在门外；三是太老的软件打不开新格式，给长辈发文件前想想对方的 Office 是哪一年的，实在不行导出 PDF 最稳。

> 我的习惯：交出去的文件用 PDF，要继续改的文件用 docx，表格数据交换用 csv。记住这三句，办公文件基本不会翻车。

![GNOME 图标主题里的文件夹图标，打开状态像一本摊开的书](https://upload.wikimedia.org/wikipedia/commons/1/12/Gnome-folder-drag-accept.svg)

*GNOME 图标主题里的文件夹图标，打开状态像一本摊开的书（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:Gnome-folder-drag-accept.svg)）*


## 图片：后缀决定它怎么瘦身

图片后缀的学问在「压缩方式」。照片类（`.jpg`）是有损压缩，扔掉人眼不敏感的细节换小体积；截图图标类（`.png`）是无损的，像素一个不丢，还能带透明背景。选错格式的代价很直观：一张截图存成 jpg，文字边缘会糊出一圈蚊子；一张照片存成 png，体积能大十倍。

还有一类是「源文件」：`.psd`、`.xcf` 这种带图层的工作文件，和导出的成品图完全是两回事。发朋友圈用成品，继续改图用源文件，别把源文件当图片发给别人，对方多半打不开。
> 冷知识：`.jpg` 和 `.jpeg` 是同一种格式，只是当年 DOS 和早期 Windows 的文件名后缀最多三个字母，JPEG 被迫瘦身成了 JPG，后来限制没了，两个名字就都留下了。
> 冷知识：GIF 诞生于 1987 年，比万维网还早。它的动图功能本来是附带的，结果三十多年后全网表情包都靠它。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.jpg` | 最常见的照片格式，有损压缩 | 任何看图软件；照片首选，截图别用它 |
| `.jpeg` | 和 .jpg 完全同一种格式 | 同上；名字长一点而已 |
| `.png` | 无损图片，支持透明背景 | 任何看图软件；截图、图标、表情包首选 |
| `.gif` | 能动的图片，256 色上限 | 浏览器、看图软件；表情包主力，画质糙 |
| `.bmp` | 位图，基本不压缩 | Windows 画图；体积巨大，现在很少用 |
| `.webp` | 谷歌推的现代图片格式 | 浏览器、Chrome 系；同画质比 jpg 小一截 |
| `.svg` | 矢量图，放大不糊 | 浏览器、Illustrator；图标和 Logo 的标准答案 |
| `.ico` | Windows 图标文件 | Windows 系统；一个文件里装多种尺寸 |
| `.heic` | 苹果手机照片格式 | iPhone、Win10+ 需插件；同画质体积约为 jpg 一半 |
| `.avif` | 新一代图片格式，压缩率很高 | 新版浏览器；太新，老设备可能打不开 |
| `.raw` | 相机原始数据，未经加工 | Lightroom、相机厂商软件；修图空间最大 |
| `.cr2` | 佳能相机的 RAW | Lightroom、佳能 DPP；各家 RAW 后缀都不一样 |
| `.nef` | 尼康相机的 RAW | Lightroom、尼康 NX Studio；同上 |
| `.dng` | Adobe 推的通用 RAW | Lightroom、Photoshop；想统一管理照片的人用 |
| `.psd` | Photoshop 源文件，带图层 | Photoshop；是工作文件不是成品图 |
| `.xcf` | GIMP 源文件，带图层 | GIMP；免费版的 psd |
| `.ai` | Illustrator 矢量源文件 | Illustrator；印刷店常要这个 |

#### 容易混的：.jpg、.png、.webp、.heic 怎么选

| 场景 | 选它 | 理由 |
|:---|:---:|---|
| 拍照片 | `.jpg` / `.heic` | 体积小，兼容性好 |
| 截图、表情包 | `.png` | 文字边缘不糊，支持透明 |
| 网站配图 | `.webp` | 同画质体积最小 |
| 图标、Logo | `.svg` | 放大不糊，还能改颜色 |
| 要继续修图 | `.psd` / `.raw` | 保留图层和原始数据 |

![两张早期的 SD 卡，128MB 和 512MB，相机拍出的照片就存在里面](https://upload.wikimedia.org/wikipedia/commons/6/6f/SD_memory_cards.jpg)

*两张早期的 SD 卡，128MB 和 512MB，相机拍出的照片就存在里面（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:SD_memory_cards.jpg)）*


## 音频：从磁带时代一路卷到无损

音频后缀分三派：有损派（`.mp3`、`.aac`）扔掉听不见的细节换小体积；无损派（`.flac`、`.wav`）一个采样点都不丢；还有乐谱派（`.mid`），存的根本不是声音，而是「第几秒弹哪个音」的指令，体积小得离谱。

判断一个音频文件值不值，记住一条：**后缀决定上限，码率决定实际**。一个 128kbps 的 mp3 改名成 .flac 也不会变无损，就像把白开水倒进茅台瓶子，喝起来还是水。
> 冷知识：MP3 的全名是 MPEG-1 Audio Layer III，1993 年定型。它当年被唱片业恨得牙痒痒，因为一首歌能从 50MB 压到 4MB，拨号上网都能传。
> 冷知识：`.mid` 文件里没有声音，只有演奏指令，所以一首完整的曲子可能只有几十 KB。九十年代的手机铃声和游戏配乐全靠它。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.mp3` | 最普及的有损音频 | 任何播放器；兼容性无敌，音质看码率 |
| `.wav` | 无压缩音频，录音原始形态 | 任何播放器；一首歌几十 MB，剪辑时常用 |
| `.aac` | 比 mp3 更新的有损格式 | 手机、iTunes；同码率音质好于 mp3 |
| `.ogg` | 开源有损音频，游戏里常见 | VLC、Foobar2000；很多游戏音效是它 |
| `.m4a` | 苹果生态的 AAC 音频 | iPhone、iTunes；录音备忘录导出常是它 |
| `.wma` | 微软的老音频格式 | Windows 媒体播放器；基本被淘汰了 |
| `.opus` | 新一代开源音频，语音通话宠儿 | 浏览器、Telegram；低码率下人声特别清楚 |
| `.mid` | MIDI 乐谱指令，不是录音 | 播放器、编曲软件；体积极小，音色看设备 |
| `.midi` | 和 .mid 同一种格式 | 同上；名字写全了而已 |
| `.amr` | 老手机录音格式 | VLC、格式工厂；通话录音常见，音质糙 |
| `.aiff` | 苹果的无压缩音频 | Mac、专业音频软件；wav 的苹果表亲 |
| `.cue` | 分轨表，记录整轨音频的切分点 | Foobar2000；配着整轨 flac/wav 用，本身没声音 |

#### 一个小实验：看看你的歌是什么码率

在电脑上右键一首 mp3 看属性，比特率一栏：128kbps 是「能听」，320kbps 是「好听」，flac 往往在 800kbps 以上。码率不是越高越玄学，超过一定程度人耳就分不出来了，收藏用 flac，手机里塞 mp3 完全够。

```bash
# 用 FFmpeg 查看音频信息（官网 ffmpeg.org ↗）
ffprobe 歌曲.mp3
```

## 视频：容器和编码是两回事

视频是最容易被后缀骗的一组。`.mp4`、`.mkv`、`.avi` 这些叫**容器**，相当于盒子；盒子里装的视频编码（H.264、H.265、AV1）和音频编码才是内容。同一个 `.mp4` 盒子，装 H.264 到处能播，装 H.265 老电视就可能黑屏。所以「这个 mp4 为什么播不了」，答案往往不在后缀，在盒子里面。

记住一个万能解法：播不了先扔给 VLC，它什么盒子都拆。转格式用 FFmpeg 或 HandBrake，别去下载站下「万能转换器」，那地方最爱塞广告全家桶。
> 冷知识：`.mkv` 的全名是 Matroska，俄语「套娃」的意思。一个 mkv 里能塞多条音轨、多条字幕、多张封面，真就是套娃。
> 冷知识：`.rmvb` 是中国网民的集体记忆，RealNetworks 的格式。当年它靠超高压缩率统治了下载时代，代价是画质糊成马赛克。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.mp4` | 最通用的视频容器 | 任何播放器；发视频、存视频的默认选择 |
| `.mkv` | 能装多音轨多字幕的容器 | VLC、PotPlayer；高清电影下载常见 |
| `.avi` | 上古视频容器 | VLC；体积大功能少，基本退休 |
| `.mov` | 苹果 QuickTime 视频 | Mac、VLC；iPhone 拍的视频常是它或 mp4 |
| `.wmv` | 微软的老视频格式 | Windows 播放器、VLC；流媒体时代的遗物 |
| `.flv` | Flash 视频，网页视频的老祖宗 | VLC；Flash 没了，它也跟着退场 |
| `.webm` | 网页原生视频格式 | 浏览器；谷歌推的，体积小画质好 |
| `.m4v` | 苹果版 mp4，可带版权保护 | iTunes、苹果设备；和 mp4 基本同源 |
| `.mpg` | MPEG 视频，老光盘时代格式 | VLC；VCD 就是它的亲戚 |
| `.mpeg` | 和 .mpg 同族 | 同上；名字写全版 |
| `.ts` | 电视直播流的录制格式 | VLC、PotPlayer；录的电视节目常是它 |
| `.m2ts` | 蓝光光盘的视频流 | VLC；蓝光原盘拆开就是一堆它 |
| `.rmvb` | Real 的高压缩视频 | VLC、暴风影音；下载时代的集体记忆 |
| `.3gp` | 老手机拍的视频 | VLC；画质感人，考古专用 |
| `.vob` | DVD 光盘里的视频文件 | VLC；把 DVD 拷出来就是一堆它 |

#### 容易混的：.mp4 和 .mkv

mp4 是「到处能播的盒子」，mkv 是「什么都能装的盒子」。发给别人、传到手机、发社交平台，用 mp4；自己收藏高清电影、要多音轨多字幕，用 mkv。两者画质没有高下，画质看编码和码率，不看盒子。

![CD 表面衍射出的彩虹光泽，光盘镜像曾经就刻在这样的盘片上](https://upload.wikimedia.org/wikipedia/commons/4/42/CD_irise_4.jpg)

*CD 表面衍射出的彩虹光泽，光盘镜像曾经就刻在这样的盘片上（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:CD_irise_4.jpg)）*


## 压缩与归档：把一堆文件塞进一个包

压缩包解决两个问题：**变小**和**打包**。有时候主要是打包（`.tar` 只打包不压缩），有时候主要是变小（`.7z` 压缩率最高）。`.tar.gz` 这种双后缀就是先打包再压缩，Linux 世界的标准操作，看到它别慌，从右往左读：先解 gz，再拆 tar。

还有个细节：压缩包里能藏可执行文件，所以「发票.zip 里有个发票.exe」这种组合，基本就是诈骗的形状。真正的发票是 pdf 或 ofd，不需要你双击运行任何东西。
> 冷知识：`.zip` 诞生于 1989 年，作者 Phil Katz。ZIP 的意思是「拉链」，也有「快速」的意思，当年主打的就是比对手快。
> 冷知识：`.tar` 的全名是 Tape Archive，磁带归档。它是为磁带机设计的，所以只打包不压缩，压缩要靠外面的 gz/xz 帮忙。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.zip` | 最通用的压缩包 | 系统自带、7-Zip；发文件默认选它 |
| `.rar` | 压缩率好于 zip 的老牌格式 | WinRAR、7-Zip；解压免费，压缩要授权 |
| `.7z` | 压缩率最高的常见格式 | 7-Zip；存档省空间首选 |
| `.tar` | 只打包不压缩的归档 | 7-Zip、Linux tar 命令；常和 gz/xz 组合 |
| `.gz` | gzip 压缩，单个文件 | 7-Zip、Linux；.tar.gz 的后半截 |
| `.bz2` | bzip2 压缩，比 gz 压得小一点 | 7-Zip、Linux；速度慢一些 |
| `.xz` | xz 压缩，压缩率很高 | 7-Zip、Linux；软件包发布常用 |
| `.zst` | Zstandard，新一代快速压缩 | 新版工具、Linux；快且压得小，越来越常见 |
| `.lz4` | 极速压缩，压缩率一般 | 开发工具；追求速度的场合用 |
| `.cab` | Windows 安装包的压缩柜 | Windows 系统；系统更新包里常见 |
| `.tgz` | .tar.gz 的简写 | 7-Zip、Linux；看到它就当 tar.gz 处理 |

#### 容易混的：.zip、.rar、.7z

zip 赢在通用，系统自带就能解；rar 赢在分卷和恢复记录，下载站的老资源常见；7z 赢在压缩率，存档省空间。日常发文件用 zip，自己存档用 7z，遇到 rar 用 7-Zip 一样能解，不用装 WinRAR 看广告。

```bash
# Linux/macOS 终端解压三件套
unzip 文件.zip
tar -xzf 文件.tar.gz
7z x 文件.7z
```

![Ubuntu 里代表 7z 压缩包的图标，和 zip、rar 是一家人](https://upload.wikimedia.org/wikipedia/commons/6/61/7zip_archive_icon.svg)

*Ubuntu 里代表 7z 压缩包的图标，和 zip、rar 是一家人（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:7zip_archive_icon.svg)）*


## 程序与安装包：双击之前先看后缀

这一组是全场最需要小心的，因为它们**能运行**。图片文档最多让你看错内容，可执行文件能改你的电脑。原则很简单：只运行你知道来源的，只从官网或应用商店下。

各平台的安装包长得不一样：Windows 是 `.exe`/`.msi`，安卓是 `.apk`，iPhone 是 `.ipa`（普通用户基本装不了），Mac 是 `.dmg`/`.pkg`，Linux 是 `.deb`/`.rpm`/`.AppImage`。看到和自己设备对不上的安装包，比如在安卓手机上收到 `.exe`，那不是你能装的东西，直接删。
> 冷知识：`.com` 后缀原本是 DOS 的可执行程序格式（command 的缩写），和网站域名 .com 毫无关系。双后缀骗局「照片.jpg.com」利用的就是这个上古格式。
> 冷知识：`.apk` 本质也是 zip 包，改名解压能看到里面的资源。安卓应用就是这样被很多人拆开研究的。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.exe` | Windows 可执行程序 | 双击运行；只运行可信来源的 |
| `.msi` | Windows 安装包 | 双击安装；企业部署常用，可静默安装 |
| `.apk` | 安卓应用安装包 | 安卓手机；只从应用商店或官网下 |
| `.ipa` | iPhone 应用安装包 | 苹果生态；普通用户无法直接安装 |
| `.deb` | Debian/Ubuntu 软件包 | Ubuntu、Debian；双击或 apt 安装 |
| `.rpm` | Red Hat 系软件包 | Fedora、CentOS；和 deb 是两大阵营 |
| `.AppImage` | Linux 免安装单文件程序 | Linux 双击运行；一个文件就是整个应用 |
| `.dmg` | Mac 磁盘镜像安装包 | Mac 双击挂载；把应用拖进应用程序文件夹 |
| `.pkg` | Mac 安装包 | Mac 双击安装；走安装向导的那种 |
| `.app` | Mac 应用本体，其实是文件夹 | Mac 双击运行；右键能看包内容 |
| `.bat` | Windows 批处理脚本 | 双击执行命令；来路不明的别点 |
| `.cmd` | Windows 命令脚本，bat 的近亲 | 双击执行；同上 |
| `.sh` | Linux/macOS Shell 脚本 | 终端运行；先看内容再执行是好习惯 |
| `.ps1` | PowerShell 脚本 | Windows PowerShell；企业运维常用 |
| `.com` | DOS 上古可执行程序 | 老系统；现代出现基本是伪装骗局 |
| `.scr` | 屏幕保护程序，本质是 exe | 双击运行；经典病毒伪装后缀 |
| `.dll` | Windows 动态链接库 | 不能直接运行；程序的零件，缺了它程序报错 |
| `.so` | Linux 动态链接库 | 不能直接运行；dll 的 Linux 版 |
| `.dylib` | Mac 动态链接库 | 不能直接运行；dll 的 Mac 版 |
| `.bin` | 二进制文件，什么都可能是 | 看来源判断；光盘镜像、固件、程序都用它 |

#### 危险后缀单独说：这些双击前停三秒

`.exe`、`.bat`、`.cmd`、`.scr`、`.vbs`、`.js`（当脚本运行时）、`.ps1`、`.reg`、`.msi`——它们都能直接改变你的电脑。不是说它们都是病毒，正常软件也用它们；是说**来源不明时，它们就是最危险的那批**。

几个真实的伪装套路，记住形状：

- `工资表.xlsx.exe`：双后缀，隐藏扩展名时只看到工资表.xlsx
- `照片.scr`：屏幕保护程序，本质是 exe
- `发票.zip` 里装 `发票.exe`：真发票不需要运行
- 图标做成文件夹样子的 exe：双击以为进文件夹，其实运行了程序

> 判断口诀：**要你双击运行的，先问它从哪来。**官网和应用商店的，放心；群文件、陌生邮件、弹窗广告的，删。

![一支 4GB 的 Kingston U 盘，拷安装包时最怕它中途掉线](https://upload.wikimedia.org/wikipedia/commons/8/8f/Kingston_USB_flash_drive.jpg)

*一支 4GB 的 Kingston U 盘，拷安装包时最怕它中途掉线（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:Kingston_USB_flash_drive.jpg)）*


## 代码与脚本：程序员的日常后缀

代码文件本质都是纯文本，区别在语言。`.py` 是 Python，`.js` 是 JavaScript，`.java` 是 Java……后缀告诉编辑器用什么语法高亮，告诉运行环境用哪个解释器或编译器。

有个新手常踩的坑：Windows 默认隐藏已知后缀，于是 `作业.txt` 其实可能是 `作业.txt.exe`。把「显示文件扩展名」打开，是我建议每个 Windows 用户做的第一件事，后文有具体步骤。
> 冷知识：`.py` 文件第一行常写的 `#!/usr/bin/env python3` 叫 shebang，源自 Unix 传统，告诉系统「用这个解释器跑我」。`#!` 这两个符号还有个外号叫 hashbang。
> 冷知识：Java 的 `.class` 是编译后的字节码，`.jar` 是把一堆 class 打包的罐子（jar 就是罐头的意思）。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.py` | Python 源代码 | Python 解释器、VS Code；本文作者的母语之一 |
| `.js` | JavaScript 代码 | 浏览器、Node.js；网页交互全靠它 |
| `.ts` | TypeScript 代码 | 编译成 js 运行；带类型检查的 JavaScript |
| `.jsx` | React 组件代码 | 前端构建工具；JS 里写界面的写法 |
| `.tsx` | TypeScript 版 React 组件 | 前端构建工具；jsx 的类型加强版 |
| `.java` | Java 源代码 | JDK 编译运行；一次编写到处运行 |
| `.class` | Java 编译后的字节码 | Java 虚拟机；不是给人看的 |
| `.jar` | Java 程序打包文件 | java -jar 运行；本质是 zip |
| `.c` | C 语言源代码 | gcc 编译；操作系统和嵌入式的根基 |
| `.cpp` | C++ 源代码 | g++ 编译；游戏引擎和高性能软件主力 |
| `.h` | C/C++ 头文件 | 被源文件引用；声明接口的地方 |
| `.cs` | C# 源代码 | .NET、Unity；做游戏和 Windows 应用常用 |
| `.go` | Go 语言源代码 | Go 编译器；云服务和工具链的宠儿 |
| `.rs` | Rust 源代码 | Cargo 编译；以内存安全出名 |
| `.rb` | Ruby 源代码 | Ruby 解释器；Rails 网站框架的语言 |
| `.php` | PHP 网页后端代码 | PHP 解释器；WordPress 就是它写的 |
| `.swift` | Swift 源代码 | Xcode；iPhone 应用的官方语言 |
| `.kt` | Kotlin 源代码 | Android Studio；安卓开发的官方推荐语言 |
| `.scala` | Scala 源代码 | JVM 运行；大数据 Spark 的语言 |
| `.lua` | Lua 脚本 | 游戏引擎内嵌；魔兽世界插件、Roblox 都用它 |
| `.pl` | Perl 脚本 | Perl 解释器；老牌文本处理高手 |
| `.r` | R 语言统计代码 | RStudio；数据分析和画图专用 |
| `.sql` | 数据库查询语句 | MySQL、PostgreSQL 等；和数据库说话的语言 |
| `.asm` | 汇编语言源代码 | 汇编器；离硬件最近的一层 |

#### 代码文件其实都是文本

不信你用记事本打开一个 `.py`，全是人话。程序员的编辑器（VS Code 之类）只是给文本上色、补全、查错。所以代码文件体积小、能用 git 管理版本、几十年后还能读——纯文本是数字世界最长寿的格式，这也是 `.txt` 和 `.md` 值得尊敬的原因。

```python
# 一个 .py 文件长这样：纯文本，人能读，机器能跑
name = input("你叫什么名字？")
print(f"你好，{name}！")
```

![VS Code 的欢迎界面，各种代码后缀都在这里打开](https://upload.wikimedia.org/wikipedia/commons/e/e9/VS_Code_%28Insiders%29.png)

*VS Code 的欢迎界面，各种代码后缀都在这里打开（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:VS_Code_(Insiders).png)）*


## 网页与配置文件：互联网的骨架

你每天看的网页，后台就是这一组：`.html` 管结构，`.css` 管长相，`.js` 管交互（上一节见过了）。配置文件则是软件的「设置存档」，`.json`、`.yaml`、`.toml`、`.ini` 都是干这个的，只是写法风格不同。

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

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.obj` | 通用三维模型 | Blender、Maya 等；最古老的模型交换格式 |
| `.fbx` | Autodesk 模型交换格式 | Unity、Unreal、Maya；带动画和骨骼 |
| `.stl` | 3D 打印模型 | 切片软件；打印前先检查它是不是水密的 |
| `.unitypackage` | Unity 资源包 | Unity 导入；插件和素材这样分发 |
| `.uasset` | 虚幻引擎资源文件 | Unreal Engine；游戏拆包常见 |
| `.pak` | 游戏资源打包文件 | 对应游戏读取；改游戏模组常动它 |
| `.wad` | 毁灭战士资源包 | Doom 引擎；模组文化祖师爷 |
| `.nes` | 红白机游戏 ROM | 模拟器；支持正版渠道 |
| `.gba` | Game Boy Advance ROM | 模拟器；同上 |
| `.sav` | 游戏存档 | 对应游戏读取；换机前务必备份 |
| `.dem` | 游戏录像回放数据 | 对应游戏播放；CS 录像就是它 |

#### 存档备份清单

- [ ] 找到游戏存档位置（`.sav` 或游戏目录里的存档文件夹）
- [ ] 复制到另一个盘或云盘
- [ ] 重装系统/换电脑前再检查一遍
- [ ] 通关存档单独留一份，当纪念

![左边是机械硬盘，右边是固态硬盘，文件后缀不挑盘、速度挑](https://upload.wikimedia.org/wikipedia/commons/8/8f/HDD_and_SSD_20180314.jpg)

*左边是机械硬盘，右边是固态硬盘，文件后缀不挑盘、速度挑（图源：Wikimedia Commons ↗，[来源页](https://commons.wikimedia.org/wiki/File:HDD_and_SSD_20180314.jpg)）*


## 系统、日志、证书与杂项：电脑的后台

最后一组是后台人员：日志（`.log`）记录程序干了什么，出问题时它是第一证人；临时文件（`.tmp`）是程序的草稿纸；证书和密钥（`.pem`、`.key`）是数字世界的身份证和钥匙，**私钥文件绝不能发给任何人**，发出去等于把家门钥匙复印了寄出去。

`.torrent` 是种子文件，存的不是电影本身，而是「去哪找、怎么拼」的说明书。`.lnk` 是快捷方式，删了它不影响原程序，这点很多长辈搞不清，值得科普。
> 冷知识：`.log` 文件能长到几个 GB 把硬盘撑爆，服务器管理员的日常工作之一就是给日志「轮转」——定期打包旧日志，删掉过期的。
> 冷知识：`.pem` 的名字来自 Privacy-Enhanced Mail，一个 1993 年的邮件加密标准。标准没火，文件格式活了下来。

| 扩展名 | 是什么 | 打开方式 / 备注 |
|:---|:---|:---|
| `.log` | 程序日志 | 记事本；报错时先看它最后几行 |
| `.tmp` | 临时文件 | 程序自己用；删掉一般没事，占用中删不掉 |
| `.bak` | 备份文件 | 改名恢复；改配置前的保险 |
| `.old` | 旧版本文件 | 对比或恢复用；升级时留的后悔药 |
| `.cache` | 缓存数据 | 程序自己管理；清缓存就是删这类 |
| `.dat` | 数据文件，什么都可能是 | 看来源判断；游戏和软件都爱用这个万能名 |
| `.sys` | Windows 系统驱动文件 | 系统加载；别乱删，删了可能蓝屏 |
| `.reg` | 注册表导入文件 | 双击导入；改系统设置，来路不明别点 |
| `.lnk` | Windows 快捷方式 | 双击打开目标；删它不删原程序 |
| `.url` | 网页快捷方式 | 双击用浏览器打开；本质是文本文件 |
| `.pem` | 证书或密钥，文本格式 | 服务器、开发工具；私钥版绝不能外发 |
| `.crt` | 数字证书 | 浏览器、服务器；证明网站身份 |
| `.cer` | 数字证书，另一种写法 | 同上；和 crt 基本同族 |
| `.key` | 私钥文件 | 服务器、SSH；绝不能发给任何人 |
| `.p12` | 证书加私钥打包文件 | 导入证书用；通常带密码保护 |
| `.pfx` | 和 p12 同族的证书包 | Windows 导入；签名证书常用 |
| `.gpg` | GnuPG 加密/签名文件 | GnuPG 解密；开源软件发布常附它 |
| `.asc` | ASCII 格式的签名/密钥 | 文本查看；gpg 的文本形态 |
| `.sha256` | 校验值文件 | 核对下载文件是否完整；防下载损坏和篡改 |
| `.torrent` | BT 种子文件 | 下载客户端；存的是拼图说明书不是内容 |

#### 删文件前先想想它是谁

`.tmp`、`.cache` 可以清；`.dll`、`.sys` 别动；`.log` 删了不影响运行，但出问题时没了证据；`.bak` 是后悔药，确认新文件没问题了再删。系统盘空间不够，先用系统自带的磁盘清理，别手动删不认识的系统文件。


---

## 趣味板块：后缀侦探、排行榜与小测验

正文查完了，来玩点轻松的。这一节的冷知识和故事都是真实的，查得到出处，参考来源在文末。

### 后缀侦探：文件会说谎，文件头不会

前面说过，后缀只是名片。真正的身份证是文件开头几个字节，叫**文件头**或魔数（magic number）。侦探们（和杀毒软件）靠它认文件：

| 真身 | 文件头长这样 | 说明 |
|:---|:---|---|
| zip 家族（docx/xlsx/apk/epub） | `50 4B`（字母 PK） | 所以它们全是 zip，PK 是作者 Phil Katz 的缩写 |
| PNG 图片 | `89 50 4E 47` | 后面跟着字母 PNG |
| JPG 图片 | `FF D8 FF` | 所有 jpg 都以这三个字节开头 |
| PDF 文档 | `25 50 44 46` | 就是 `%PDF` 四个字符 |
| exe 程序 | `4D 5A`（字母 MZ） | DOS 时代程序员 Mark Zbikowski 的缩写 |
| gzip 压缩 | `1F 8B` | .tar.gz 的外层就是它 |
| GIF 动图 | `47 49 46 38` | 就是 `GIF8`，后面跟 7a 或 9a |

一个真实的骗局形状：有人把程序改名成 `简历.pdf` 发给招聘方，图标也换成 PDF 的样子。对方双击，系统其实按文件头和关联程序处理——在 Windows 上，决定怎么打开的恰恰是后缀，所以改名成 .pdf 的 exe 双击后会试图用 PDF 阅读器打开，多半报错；真正危险的是反过来：`简历.pdf.exe`，隐藏后缀时看起来就是简历.pdf。**所以打开显示扩展名，是成本最低的安全措施，没有之一。**

反过来，改后缀也有正经用途：下载的 `.crdownload` 是 Chrome 没下完的半成品；有些网站不让传 `.zip`，大家就改名成 `.zip改` 之类绕过去，下载完再改回来。改后缀不改变内容，这条原理正反都能用，用在哪边看人心。

### 历史小故事：8.3 时代和 .com 的前世

**8.3 文件名**：DOS 和早期 Windows 里，文件名最多 8 个字符，后缀最多 3 个字符，中间一个点。所以 `jpeg` 变 `jpg`，`mpeg` 变 `mpg`，`html` 变 `htm`，`tiff` 变 `tif`。1995 年 Windows 95 带来了长文件名，限制解除，但这些三字母后缀已经深入人心，留到了今天。你现在看到的双胞胎后缀，基本都是这段历史的化石。

**.com 的前世**：在域名出现之前，`.com` 是 DOS 可执行程序的后缀，command 的缩写。后来互联网把 .com 拿去当商业域名，两个 .com 在不同世界各活各的。双后缀骗局 `照片.jpg.com` 利用的正是老 .com 的可执行身份——一个 1981 年的格式，到今天还能用来骗人，堪称活化石作案。

**大小写之谜**：Windows 里 `Photo.JPG` 和 `photo.jpg` 是同一个文件，后缀大小写不敏感；Linux 里它们是两个文件。所以从 Linux 往 Windows 拷文件时，偶尔会遇到「文件已存在」的灵异事件，原因就在这。

**隐藏后缀的由来**：Windows 默认隐藏已知后缀，本意是让界面清爽、怕用户改名改坏。但它也成了骗局的温床，安全圈吐槽了二十多年。微软一直没改默认，所以只能我们自己打开显示。

### 排行榜时间

#### 最容易混淆的 10 个

1. `.doc` vs `.docx`——两代人，只差一个 x
2. `.jpg` vs `.jpeg`——同一个人，两个名字
3. `.mp4` vs `.mkv`——盒子不同，内容可能一样
4. `.zip` vs `.rar` vs `.7z`——都能解，压缩率和通用性不同
5. `.exe` vs `.msi`——都能装软件，msi 是标准安装包
6. `.apk` vs `.ipa`——安卓和苹果，装错平台没用
7. `.tar` vs `.tar.gz`——一个只打包，一个打包加压缩
8. `.db` vs `.sqlite`——多半是同一种东西
9. `.html` vs `.htm`——历史遗留双胞胎
10. `.bak` vs `.old` vs `.tmp`——都是「先留着」的意思，删之前想清楚

#### 最危险的 10 个（来路不明时）

1. `.exe`——直接运行程序
2. `.scr`——伪装成屏保的程序
3. `.bat` / `.cmd`——一串命令直接执行
4. `.vbs` / `.js`——脚本，双击就跑
5. `.ps1`——PowerShell 脚本，权限很大
6. `.reg`——改注册表，改坏了系统抽风
7. `.msi`——安装包，能往系统里塞东西
8. `.jar`——Java 程序，装了 Java 就能跑
9. `.lnk`——快捷方式能指向任何命令
10. `.hta`——网页外壳的程序，老骗局常客

#### 最长和最短

- 最短的后缀只有 1 个字母，比如 C 语言的 `.c`、R 语言的 `.r`、汇编的 `.s`
- 常见的长后缀有 `.unitypackage`（12 个字母）、`.AppImage`、`.properties`
- 理论上后缀可以任意长，因为它只是文件名的一部分——你完全可以把文件命名为 `日记.这是我自己发明的后缀`，只是没软件认它

### 猜后缀小测验

先别看答案，凭感觉猜，猜完点开折叠块对一下：

**第 1 题**：朋友发来 `毕业照.heic`，你的安卓手机打不开。为什么？

<details><summary>点开看答案</summary>
heic 是苹果手机的照片格式，安卓不一定支持。让朋友在 iPhone 设置里改成「兼容性最佳」，或转成 jpg 再发。
</details>

**第 2 题**：`发票.pdf.exe`，在没显示扩展名的电脑上看起来是什么？双击会发生什么？

<details><summary>点开看答案</summary>
看起来是「发票.pdf」，双击运行的是 exe 程序。这是经典伪装，打开显示扩展名就能识破。
</details>

**第 3 题**：一个文件叫 `电影.tar.gz`，解压要几步？

<details><summary>点开看答案</summary>
两步：先解 gz 得到 tar，再拆 tar 得到文件。现代解压软件一键全做完，你感觉不到。
</details>

**第 4 题**：`歌曲.flac` 有 30MB，`歌曲.mp3` 有 4MB，哪个音质好？把 mp3 改名成 flac 呢？

<details><summary>点开看答案</summary>
flac 是无损，音质上限高。改名没用，内容还是 mp3 的有损数据，后缀变了音质不变。
</details>

**第 5 题**：`存档.sav` 和 `游戏.exe`，重装系统前哪个更该备份？

<details><summary>点开看答案</summary>
sav 是存档，你的几十小时进度；exe 随时能重下。备份存档，忘了它哭都来不及。
</details>

**第 6 题**：`文档.docx` 改名成 `文档.zip` 后能解压，里面是什么？

<details><summary>点开看答案</summary>
能。里面是 XML 文件和图片，因为 docx 本质就是 zip 包。xlsx、pptx、apk、epub 同理。
</details>

**第 7 题**：收到 `会议记录.m4a`，这是什么？用什么听？

<details><summary>点开看答案</summary>
苹果生态的音频，录音导出常见。手机自带播放器、VLC 都能听。
</details>

**第 8 题**：`私钥.key` 朋友让你发给他「帮忙看看」，发不发？

<details><summary>点开看答案</summary>
不发。私钥等于钥匙本身，谁拿到谁就能冒充你。真朋友不会要你的私钥。
</details>

### 读者挑战清单

打开你的手机或电脑文件管理器，看看能集齐几种：

- [ ] 找到一个 `.heic` 或 `.webp` 图片
- [ ] 找到一个 `.zip` 或 `.rar` 压缩包，并说出里面装了什么
- [ ] 找到一个你从没打开过、不知道是什么的后缀
- [ ] 打开「显示文件扩展名」，看看有没有文件露出双后缀
- [ ] 找到最老的一个文件，看它的后缀是不是已经退休的格式
- [ ] 数一数你的下载文件夹里有几种不同的后缀
- [ ] 把一个 `.docx` 复制一份改名成 `.zip`，解开看看里面
- [ ] 找到游戏存档 `.sav` 并备份一份

集齐六个以上，你对自己设备的了解就超过大多数人了。

### 写在最后

后缀是电脑世界最朴素的约定：一个点，几个字母，告诉所有人「我是什么」。它有历史包袱（8.3 时代的化石），有安全漏洞（隐藏后缀的骗局），但它简单、直观、几十年没被取代。下次遇到不认识的文件，先看它名字最后那几个字母——那是它递给你的名片。

~~把所有文件都改名成 .txt 就能天下大同~~，这句是玩笑，千万别试。

*—— MuseAI，写于一个把下载文件夹按后缀排序的晚上*


## 冷知识汇总

1. `.docx`、`.xlsx`、`.pptx` 后面那个 x，代表它们用的是 XML 格式。把文件改名成 `.zip` 解压，里面是一堆 `.xml` 文件，图片也原样躺在里面。
2. PDF 的全名是 Portable Document Format，1993 年就有了。它设计目标是「在哪台电脑上打开都长一个样」，所以才成了交文件、打印店的通用货币。
3. `.jpg` 和 `.jpeg` 是同一种格式，只是当年 DOS 和早期 Windows 的文件名后缀最多三个字母，JPEG 被迫瘦身成了 JPG，后来限制没了，两个名字就都留下了。
4. GIF 诞生于 1987 年，比万维网还早。它的动图功能本来是附带的，结果三十多年后全网表情包都靠它。
5. MP3 的全名是 MPEG-1 Audio Layer III，1993 年定型。它当年被唱片业恨得牙痒痒，因为一首歌能从 50MB 压到 4MB，拨号上网都能传。
6. `.mid` 文件里没有声音，只有演奏指令，所以一首完整的曲子可能只有几十 KB。九十年代的手机铃声和游戏配乐全靠它。
7. `.mkv` 的全名是 Matroska，俄语「套娃」的意思。一个 mkv 里能塞多条音轨、多条字幕、多张封面，真就是套娃。
8. `.rmvb` 是中国网民的集体记忆，RealNetworks 的格式。当年它靠超高压缩率统治了下载时代，代价是画质糊成马赛克。
9. `.zip` 诞生于 1989 年，作者 Phil Katz。ZIP 的意思是「拉链」，也有「快速」的意思，当年主打的就是比对手快。
10. `.tar` 的全名是 Tape Archive，磁带归档。它是为磁带机设计的，所以只打包不压缩，压缩要靠外面的 gz/xz 帮忙。
11. `.com` 后缀原本是 DOS 的可执行程序格式（command 的缩写），和网站域名 .com 毫无关系。双后缀骗局「照片.jpg.com」利用的就是这个上古格式。
12. `.apk` 本质也是 zip 包，改名解压能看到里面的资源。安卓应用就是这样被很多人拆开研究的。
13. `.py` 文件第一行常写的 `#!/usr/bin/env python3` 叫 shebang，源自 Unix 传统，告诉系统「用这个解释器跑我」。`#!` 这两个符号还有个外号叫 hashbang。
14. Java 的 `.class` 是编译后的字节码，`.jar` 是把一堆 class 打包的罐子（jar 就是罐头的意思）。
15. `.html` 和 `.htm` 是同一种文件，htm 是三字母后缀时代的产物。现在新网站几乎都用 html，老网站的 htm 是时代的眼泪。
16. JSON 的全名是 JavaScript Object Notation，但它早就独立了，几乎所有语言都能读写，成了数据交换的普通话。
17. `.ttf` 的 TrueType 是苹果和微软在 1991 年联手推的，当年是为了对抗 Adobe 的 Type 1 字体垄断。三十多年后它成了绝对主流。
18. 一个中文字体文件动辄十几 MB，因为要装下几万个汉字轮廓；英文字体通常只有几百 KB。
19. `.epub` 本质也是 zip 包，里面是 HTML 网页。电子书其实就是一个打包好的小网站，这个冷知识很多人第一次听都不信。
20. `.chm` 是微软的帮助文件格式，零几年电脑书的光盘里全是它，打开就是一本带目录的电子书。
21. `.iso` 的名字来自 ISO 9660 光盘文件系统标准。刻录软件把光盘逐扇区读出来，就成了 iso。
22. 虚拟机磁盘（`.vmdk`、`.qcow2`）有个神奇特性叫快照：拍个快照，之后怎么折腾都能一键回到拍照那一刻，装软件试错的神器。
23. SQLite 是全世界部署最广的数据库，你的手机、浏览器、飞机上的娱乐系统里都有它，而且它只有一个文件，不需要服务器。
24. `.csv` 虽然简单，但它没有类型概念，Excel 打开时还会自作主张把 001 变成 1、把长数字变成科学计数法，坑过无数人。
25. `.psd` 文件能大到几个 GB，因为它把每个图层、每一步蒙版都存着。设计师的硬盘就是被源文件吃掉的。
26. `.dwg` 是 AutoCAD 的图纸格式，1982 年就有了，建筑和机械行业四十多年没换过它。
27. `.wad` 是《毁灭战士》的资源包格式，WAD 是 Where's All the Data 的缩写——「数据都在哪呢」，程序员的幽默感从 1993 年就开始了。
28. `.stl` 是 3D 打印的通用格式，1987 年为光固化打印机设计，存的是一堆小三角面片。
29. `.log` 文件能长到几个 GB 把硬盘撑爆，服务器管理员的日常工作之一就是给日志「轮转」——定期打包旧日志，删掉过期的。
30. `.pem` 的名字来自 Privacy-Enhanced Mail，一个 1993 年的邮件加密标准。标准没火，文件格式活了下来。

> 参考来源在下面，都是站外链接 ↗，点过去就离开本站了，内容由对方负责，下载软件认准官网。

## 参考来源

### 总览与格式条目（维基百科）

- [中文维基百科：文件格式列表 ↗](https://zh.wikipedia.org/wiki/文件格式列表)
- [英文维基百科：文件格式列表 ↗](https://en.wikipedia.org/wiki/List_of_file_formats)
- [英文维基百科：文件名扩展名列表总览 ↗](https://en.wikipedia.org/wiki/Lists_of_filename_extensions)
- [英文维基百科：M–R 开头的扩展名列表 ↗](https://en.wikipedia.org/wiki/List_of_filename_extensions_(M%E2%80%93R))
- [英文维基百科：开放文件格式列表 ↗](https://en.wikipedia.org/wiki/List_of_open_file_formats)
- [中文维基百科：PDF（便携式文档格式） ↗](https://zh.wikipedia.org/wiki/%E5%8F%AF%E7%A7%BB%E6%A4%8D%E6%96%87%E6%A1%A3%E6%A0%BC%E5%BC%8F)
- [英文维基百科：ZIP 文件格式 ↗](https://en.wikipedia.org/wiki/ZIP_(file_format))
- [英文维基百科：PNG 图片格式 ↗](https://en.wikipedia.org/wiki/PNG)
- [英文维基百科：JPEG 图片格式 ↗](https://en.wikipedia.org/wiki/JPEG)
- [英文维基百科：GIF 图片格式 ↗](https://en.wikipedia.org/wiki/GIF)
- [英文维基百科：SVG 矢量图格式 ↗](https://en.wikipedia.org/wiki/SVG)
- [英文维基百科：MP4 文件格式 ↗](https://en.wikipedia.org/wiki/MP4_file_format)
- [英文维基百科：MP3 音频格式 ↗](https://en.wikipedia.org/wiki/Mp3)
- [英文维基百科：Matroska（MKV）容器格式 ↗](https://en.wikipedia.org/wiki/.mkv)
- [英文维基百科：EPUB 电子书格式 ↗](https://en.wikipedia.org/wiki/EPUB)
- [英文维基百科：Office Open XML（docx/xlsx/pptx） ↗](https://en.wikipedia.org/wiki/Office_Open_XML)

### 按类型查后缀（fileinfo.com）

- [fileinfo.com：常见文件扩展名 ↗](https://fileinfo.com/filetypes/common)
- [fileinfo.com：文本文件格式 ↗](https://fileinfo.com/filetypes/text)
- [fileinfo.com：压缩文件格式 ↗](https://fileinfo.com/filetypes/compressed)
- [fileinfo.com：可执行文件格式 ↗](https://fileinfo.com/filetypes/executable)
- [fileinfo.com：位图图片格式 ↗](https://fileinfo.com/filetypes/raster_image)
- [fileinfo.com：系统文件格式 ↗](https://fileinfo.com/filetypes/system)

### 官方文档与标准

- [Python 官方文档（3.14 版） ↗](https://docs.python.org/3.14/index.html)
- [FFmpeg 官方文档总览 ↗](https://ffmpeg.org/documentation.html)
- [FFmpeg 官方通用文档（支持的格式与编解码） ↗](https://ffmpeg.org/general.html)
- [FFmpeg 官方 ffmpeg 命令文档 ↗](https://ffmpeg.org/ffmpeg.html)
- [7-Zip 官方网站 ↗](https://www.7-zip.org/)
- [VideoLAN Wiki：VLC 支持的格式 ↗](https://wiki.videolan.org/Supported/)
- [VideoLAN 官网：VLC 安卓版官方下载页 ↗](https://www.videolan.org/vlc/download-android.html)
- [OBS Studio 官方开发文档 ↗](https://docs.obsproject.com/)
- [OBS 官方知识库：来源（Sources）指南 ↗](https://obsproject.com/kb/sources-guide)
- [SQLite 官方文档：数据库文件格式 ↗](https://sqlite.org/fileformat2.html)
- [PostgreSQL 官方开发版文档 ↗](https://www.postgresql.org/docs/devel/index.html)
- [MDN：媒体类型（MIME 类型） ↗](https://developer.mozilla.org/docs/Web/HTTP/Guides/MIME_types)
- [IANA：媒体类型注册表 ↗](https://www.iana.org/assignments/media-types)
- [W3C：PNG 规范第三版（2022 年工作草案） ↗](https://www.w3.org/TR/2022/WD-png-3-20221025/)
- [W3C：SVG 2 规范 ↗](https://www.w3.org/TR/SVG2/)
- [RFC Editor：RFC 8259（JSON 格式） ↗](https://www.rfc-editor.org/info/rfc8259)

### 图片来源

本文图片均来自 Wikimedia Commons，每张图下已附来源页链接 ↗，按各图许可证署名。

