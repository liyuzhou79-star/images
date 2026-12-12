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