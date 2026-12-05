因为本人比较喜欢`Bing`的每日一图，在树莓派4b上也使用[1panel](https://github.com/1Panel-dev/1Panel)部署了每天下载的脚本，`1080p`与`4k`分别下载，目前已经正常运行一年有余，现在拿出来进行分享
本项目有三个部分组成，`Csharp`，`Python`和`Check_shell`，第一个是编译为单个可执行文件，配合定时任务在本地获取图片，第二个是在发现计划任务执行错误或者忘记执行时，补漏用，最后一个是在树莓派上直接运行的脚本，检查是否存在遗漏
## Bing 每日一图 · 最近 7 天

<!-- bing-daily:start -->
<!-- bing-date: 2026-12-05 -->

<table>
<thead><tr><th scope="col">日期</th><th scope="col">US</th><th scope="col">CN</th><th scope="col">JP</th></tr></thead>
<tbody>
<tr><th scope="row">2026-12-05</th><td><a href="https://www.bing.com/th?id=OHR.SanibelMangroves_EN-US7417090778_1920x1080.jpg"><img src="assets/bing-week/9d35b2b13f4ac505a51d.jpg" alt="US 2026-12-05 · Bowman&#x27;s Beach Mangrove Canal, Sanibel Island, Florida" width="224"></a><br>Bowman&#x27;s Beach Mangrove Canal, Sanibel Island, Florida<br><a href="https://www.bing.com/th?id=OHR.SanibelMangroves_EN-US7417090778_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SanibelMangroves_EN-US7417090778_UHD.jpg">4K 原图</a><br><sub>© Diana Robinson Photography/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.SanibelMangroves_ZH-CN3894715519_1920x1080.jpg"><img src="assets/bing-week/9d35b2b13f4ac505a51d.jpg" alt="CN 2026-12-05 · 鲍曼海滩红树林运河，萨尼贝尔岛，佛罗里达州，美国" width="224"></a><br>鲍曼海滩红树林运河，萨尼贝尔岛，佛罗里达州，美国<br><a href="https://www.bing.com/th?id=OHR.SanibelMangroves_ZH-CN3894715519_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SanibelMangroves_ZH-CN3894715519_UHD.jpg">4K 原图</a><br><sub>© Diana Robinson Photography/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.SanibelMangroves_JA-JP9170961291_1920x1080.jpg"><img src="assets/bing-week/9d35b2b13f4ac505a51d.jpg" alt="JP 2026-12-05 · ボウマンズ・ビーチのマングローブ水路、サニベル島、フロリダ州、アメリカ" width="224"></a><br>ボウマンズ・ビーチのマングローブ水路、サニベル島、フロリダ州、アメリカ<br><a href="https://www.bing.com/th?id=OHR.SanibelMangroves_JA-JP9170961291_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SanibelMangroves_JA-JP9170961291_UHD.jpg">4K 原图</a><br><sub>© Diana Robinson Photography/Getty Images</sub></td></tr>
<tr><th scope="row">2026-12-04</th><td><a href="https://www.bing.com/th?id=OHR.CheetahLove_EN-US7276134357_1920x1080.jpg"><img src="assets/bing-week/d3bfcfdb0ef13389ded4.jpg" alt="US 2026-12-04 · Cheetah female and cub, Samburu, Kenya" width="224"></a><br>Cheetah female and cub, Samburu, Kenya<br><a href="https://www.bing.com/th?id=OHR.CheetahLove_EN-US7276134357_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.CheetahLove_EN-US7276134357_UHD.jpg">4K 原图</a><br><sub>© Andy Rouse/Nature Picture Library</sub></td><td><a href="https://www.bing.com/th?id=OHR.CheetahLove_ZH-CN3674247757_1920x1080.jpg"><img src="assets/bing-week/d3bfcfdb0ef13389ded4.jpg" alt="CN 2026-12-04 · 雌猎豹与幼崽，桑布鲁地区，肯尼亚" width="224"></a><br>雌猎豹与幼崽，桑布鲁地区，肯尼亚<br><a href="https://www.bing.com/th?id=OHR.CheetahLove_ZH-CN3674247757_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.CheetahLove_ZH-CN3674247757_UHD.jpg">4K 原图</a><br><sub>© Andy Rouse/Nature Picture Library</sub></td><td><a href="https://www.bing.com/th?id=OHR.CheetahLove_JA-JP7837288221_1920x1080.jpg"><img src="assets/bing-week/d3bfcfdb0ef13389ded4.jpg" alt="JP 2026-12-04 · チーターの母子、サンブル、ケニア" width="224"></a><br>チーターの母子、サンブル、ケニア<br><a href="https://www.bing.com/th?id=OHR.CheetahLove_JA-JP7837288221_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.CheetahLove_JA-JP7837288221_UHD.jpg">4K 原图</a><br><sub>© Andy Rouse/Nature Picture Library</sub></td></tr>
<tr><th scope="row">2026-12-03</th><td><a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_EN-US7128870149_1920x1080.jpg"><img src="assets/bing-week/8c121681f5ae2c16a5c7.jpg" alt="US 2026-12-03 · Indian banyan tree on arch ruin, Ranthambore National Park, India" width="224"></a><br>Indian banyan tree on arch ruin, Ranthambore National Park, India<br><a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_EN-US7128870149_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_EN-US7128870149_UHD.jpg">4K 原图</a><br><sub>© Vincent Grafhorst/Minden Pictures</sub></td><td><a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_ZH-CN3012138144_1920x1080.jpg"><img src="assets/bing-week/8c121681f5ae2c16a5c7.jpg" alt="CN 2026-12-03 · 拱门遗迹上的孟加拉榕，伦滕波尔国家公园，印度" width="224"></a><br>拱门遗迹上的孟加拉榕，伦滕波尔国家公园，印度<br><a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_ZH-CN3012138144_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_ZH-CN3012138144_UHD.jpg">4K 原图</a><br><sub>© Vincent Grafhorst/Minden Pictures</sub></td><td><a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_JA-JP7585568374_1920x1080.jpg"><img src="assets/bing-week/8c121681f5ae2c16a5c7.jpg" alt="JP 2026-12-03 · アーチ状の遺跡に根を張るベンガルボダイジュ、ランタンボール国立公園、インド" width="224"></a><br>アーチ状の遺跡に根を張るベンガルボダイジュ、ランタンボール国立公園、インド<br><a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_JA-JP7585568374_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.FicasBenghalensis_JA-JP7585568374_UHD.jpg">4K 原图</a><br><sub>© Vincent Grafhorst/Minden Pictures</sub></td></tr>
<tr><th scope="row">2026-12-02</th><td><a href="https://www.bing.com/th?id=OHR.ValettaSunrise_EN-US6993641480_1920x1080.jpg"><img src="assets/bing-week/67735fa9e3a6a60ea9f9.jpg" alt="US 2026-12-02 · The historic city of Valletta, Malta" width="224"></a><br>The historic city of Valletta, Malta<br><a href="https://www.bing.com/th?id=OHR.ValettaSunrise_EN-US6993641480_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.ValettaSunrise_EN-US6993641480_UHD.jpg">4K 原图</a><br><sub>© RudyBalasko/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.ValettaSunrise_ZH-CN2806828520_1920x1080.jpg"><img src="assets/bing-week/67735fa9e3a6a60ea9f9.jpg" alt="CN 2026-12-02 · 瓦莱塔历史名城，马耳他" width="224"></a><br>瓦莱塔历史名城，马耳他<br><a href="https://www.bing.com/th?id=OHR.ValettaSunrise_ZH-CN2806828520_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.ValettaSunrise_ZH-CN2806828520_UHD.jpg">4K 原图</a><br><sub>© RudyBalasko/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.ValettaSunrise_JA-JP6687467601_1920x1080.jpg"><img src="assets/bing-week/67735fa9e3a6a60ea9f9.jpg" alt="JP 2026-12-02 · 歴史ある街バレッタ、マルタ" width="224"></a><br>歴史ある街バレッタ、マルタ<br><a href="https://www.bing.com/th?id=OHR.ValettaSunrise_JA-JP6687467601_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.ValettaSunrise_JA-JP6687467601_UHD.jpg">4K 原图</a><br><sub>© RudyBalasko/Getty Images</sub></td></tr>
<tr><th scope="row">2026-12-01</th><td><a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_EN-US6872270978_1920x1080.jpg"><img src="assets/bing-week/93c5d93e0b97a7d0d2bb.jpg" alt="US 2026-12-01 · Emperor penguins, Queen Maud Land, Antarctica" width="224"></a><br>Emperor penguins, Queen Maud Land, Antarctica<br><a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_EN-US6872270978_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_EN-US6872270978_UHD.jpg">4K 原图</a><br><sub>© Stefan Christmann/Nature Picture Library</sub></td><td><a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_ZH-CN2597241765_1920x1080.jpg"><img src="assets/bing-week/93c5d93e0b97a7d0d2bb.jpg" alt="CN 2026-12-01 · 帝企鹅，毛德皇后地，南极洲" width="224"></a><br>帝企鹅，毛德皇后地，南极洲<br><a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_ZH-CN2597241765_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_ZH-CN2597241765_UHD.jpg">4K 原图</a><br><sub>© Stefan Christmann/Nature Picture Library</sub></td><td><a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_JA-JP6380186191_1920x1080.jpg"><img src="assets/bing-week/93c5d93e0b97a7d0d2bb.jpg" alt="JP 2026-12-01 · コウテイペンギン、クイーンモードランド、南極" width="224"></a><br>コウテイペンギン、クイーンモードランド、南極<br><a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_JA-JP6380186191_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.EmperorAntarctica_JA-JP6380186191_UHD.jpg">4K 原图</a><br><sub>© Stefan Christmann/Nature Picture Library</sub></td></tr>
<tr><th scope="row">2026-11-30</th><td><a href="https://www.bing.com/th?id=OHR.QuiraingSkye_EN-US6751305839_1920x1080.jpg"><img src="assets/bing-week/343745a1592b63e4956e.jpg" alt="US 2026-11-30 · The Quiraing, Trotternish, Isle of Skye, Scotland" width="224"></a><br>The Quiraing, Trotternish, Isle of Skye, Scotland<br><a href="https://www.bing.com/th?id=OHR.QuiraingSkye_EN-US6751305839_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.QuiraingSkye_EN-US6751305839_UHD.jpg">4K 原图</a><br><sub>© Matt Anderson Photography/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.QuiraingSkye_ZH-CN0793055710_1920x1080.jpg"><img src="assets/bing-week/343745a1592b63e4956e.jpg" alt="CN 2026-11-30 · 奎雷英，特罗特尼什半岛，斯凯岛，苏格兰" width="224"></a><br>奎雷英，特罗特尼什半岛，斯凯岛，苏格兰<br><a href="https://www.bing.com/th?id=OHR.QuiraingSkye_ZH-CN0793055710_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.QuiraingSkye_ZH-CN0793055710_UHD.jpg">4K 原图</a><br><sub>© Matt Anderson Photography/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.QuiraingSkye_JA-JP6082295235_1920x1080.jpg"><img src="assets/bing-week/343745a1592b63e4956e.jpg" alt="JP 2026-11-30 · クイラング、トロッターニッシュ半島、スカイ島、スコットランド" width="224"></a><br>クイラング、トロッターニッシュ半島、スカイ島、スコットランド<br><a href="https://www.bing.com/th?id=OHR.QuiraingSkye_JA-JP6082295235_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.QuiraingSkye_JA-JP6082295235_UHD.jpg">4K 原图</a><br><sub>© Matt Anderson Photography/Getty Images</sub></td></tr>
<tr><th scope="row">2026-11-29</th><td><a href="https://www.bing.com/th?id=OHR.SommaroyBridge_EN-US6643887924_1920x1080.jpg"><img src="assets/bing-week/78e2b93610e48825228e.jpg" alt="US 2026-11-29 · Sommarøy Bridge from above, Tromso, Norway" width="224"></a><br>Sommarøy Bridge from above, Tromso, Norway<br><a href="https://www.bing.com/th?id=OHR.SommaroyBridge_EN-US6643887924_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SommaroyBridge_EN-US6643887924_UHD.jpg">4K 原图</a><br><sub>© Roberto Moiola/Sysaworld/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.SommaroyBridge_ZH-CN0060105443_1920x1080.jpg"><img src="assets/bing-week/78e2b93610e48825228e.jpg" alt="CN 2026-11-29 · 俯瞰挪威特罗姆瑟的索马若伊大桥" width="224"></a><br>俯瞰挪威特罗姆瑟的索马若伊大桥<br><a href="https://www.bing.com/th?id=OHR.SommaroyBridge_ZH-CN0060105443_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SommaroyBridge_ZH-CN0060105443_UHD.jpg">4K 原图</a><br><sub>© Roberto Moiola/Sysaworld/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.SommaroyBridge_JA-JP5698715932_1920x1080.jpg"><img src="assets/bing-week/78e2b93610e48825228e.jpg" alt="JP 2026-11-29 · 上空から見たソマロイ橋、トロムソ、ノルウェー" width="224"></a><br>上空から見たソマロイ橋、トロムソ、ノルウェー<br><a href="https://www.bing.com/th?id=OHR.SommaroyBridge_JA-JP5698715932_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SommaroyBridge_JA-JP5698715932_UHD.jpg">4K 原图</a><br><sub>© Roberto Moiola/Sysaworld/Getty Images</sub></td></tr>
</tbody>
</table>
<!-- bing-daily:end -->

GitHub Actions 每天北京时间 20:17 查阅 [npanuhin 归档](https://github.com/npanuhin/Bing-Wallpaper-Archive)，从 US、CN、JP 都已收录的最新一天往前展示 7 天。点击各区缩略图可打开 1080p 图片。有通过尺寸校验的 UHD 图片时会附上 4K 原图链接。也可在 [Actions](https://github.com/LittleCabbage-00/BingPic/actions/workflows/bing-daily.yml) 手动更新。

## 下载三区图片

需要 Python 3.10 或更新版本。以下命令回查最近 5 天，按 `Image/Bing/{1080p,4k}/{US,CN,JP}` 保存图片。

```shell
python -m pip install -r Python/requirements-daily.txt
python Python/bing_daily.py download Image/Bing
```

可加 `--date YYYY-MM-DD` 指定回查窗口的最后一天。脚本会跳过已有文件。CN 和 JP 的同日图片与 US 指纹相近且 US 像素数不小于区域图时，跳过区域副本。4K 只取 2019-05-01 起的 Bing UHD 原图，下载后检查实际像素尺寸。

## CSharp
本部分采用官方api获取下载链接 [官方接口](https://www.bing.com/HPImageArchive.aspx?format=js&idx=0&n=1) ，使用了第三方库`Newtonsoft.Json`，编译前请下载好
```shell
dotnet add package Newtonsoft.Json
```
本部分下载分为`1080p`和`4k`，使用方法一样，两个项目采用命令行在控制台创建，要编译请自行下载`dotnet`， [.Net下载](https://dotnet.microsoft.com/en-us/download)  
项目创建方法为在命令行直接创建
```shell
donet new console -n BingImage
```
本项目没有使用`IDE`，故没有`.sln`文件，如果需要修改程序，请直接修改`Program.cs`文件，注释还算比较完整
### 编译
如果需要编译为单个可执行文件，编译目标为`Windows`为例，请在`BingPic\CSharp\BingImage-1080p`文件夹或者`BingPic\CSharp\BingImage-4k`文件夹内打开命令行，并输入
```shell
dotnet publish -r win-x64 -c Release --self-contained
```
如果要编译为其他平台的可执行文件，可以把`win-x64`进行替换，例如给树莓派4b编译，可以替换为`linux-arm64`  
编译完成后，可以在`bin`文件夹内的`Publish`里面找到单个的可执行文件
### 使用说明
该程序可以直接运行，在命令行里面输入保存路径，例如：
![image](https://github.com/user-attachments/assets/5589f0a2-1c30-422b-8e90-dd72ba33c81e)
也可以在运行时，在后面加上保存路径作为参数，例如：
![image](https://github.com/user-attachments/assets/b4155301-d51f-4527-8551-6cf3742d1c4b)

## Python
本部分采用第三方api实现 [第三方接口网站](https://bing.ee123.net/)
程序使用了第三方库`requests`，如果需要运行，请先下载第三方库的依赖
```shell
pip install requests
```
### API说明
> 获取当日图像 https://bing.ee123.net/img/ (1080P图像) https://bing.ee123.net/img/4k (4k图像)  \
> 随机图像 https://bing.ee123.net/img/rand \
> 可请求分辨率：UHD , 1920x1200 , 1920x1080 , 1366x768 , 1280x768 ,1024x768 , 800x600 , 800x480 , 768x1280 ,720x1280 , 640x480 , 480x800 , 400x240 , 320x240 , 240x320
> > 参数说明：https://bing.ee123.net/img/?date=20250630&size=1920x1080&imgtype=jpg&type=json \
> > date=20250630  指定日期（2010/01/01到现在），随机图像API时无效，可省略 \
> > size=1920x1080 | w1600 | h900  指定图像分辨率、宽度及高度，设定一项即可，可省略 \
> > imgtype=jpg  支持格式为jpg和webp，默认返回jpg图像，可省略 \
> > type=json  返回JSON格式数据，为空则直接返回图像

### 使用说明
本部分分为`Batch`和`Single`，`Batch`是批量下载，`Single`为指定日期单个下载，两个的使用方法类似
对于批量下载，使用时请自行修改`start_date`和`end_date`，运行时，将会在程序运行的目录创建以年份为单位的文件夹，并将对应年份的图片放进去 
![image](https://github.com/user-attachments/assets/4852aa29-098f-4129-815d-20d2e2bf8250)  
对于单个文件，使用时请自行修改 `date`，运行时将会把下载的图片自动放在程序运行的目录中  
![image](https://github.com/user-attachments/assets/8a5be56a-74e8-4b44-8fce-f973e7be9168)

> ps:由于使用的是第三方api，在实际使用时发现，`4k`图片在`2019-05-09`之前，并没有达到4k分辨率，如对`2019-05-09`之前的4k图片有需要，请寻找其他第三方api

## Check_shell
此部分是基于`zsh`编写的脚本，使用正则表达式匹配当前文件夹内的图片文件名，并打印出缺失的图片名称，请根据`1080p`和`4k`的文件夹，分别使用脚本，具体有两种使用方式 \
第一个是直接运行该脚本，它会检查出今年从`01-01`到运行脚本的日期之间是否有图片遗漏，如果有，则会打印出遗漏的图片名称，没有，则会打印出`no pic`  \
![image](https://github.com/user-attachments/assets/d8d58751-32cc-499b-bb53-b0bbf2b30f61)

第二个是在脚本后面跟上年份，例如：
```shell
./check_pic.sh 2023 
```
则该脚本会打印出2023年缺失的图片名称，如果没有，也会打印出`no pic`  \
![image](https://github.com/user-attachments/assets/3da7c51f-bc8f-4d66-9d8d-740a218d625e)  \
如果存在遗漏，则会在下面直接打印出缺失的图片名称  \
![image](https://github.com/user-attachments/assets/a936d9e7-c7a1-45e0-91af-3d4a46ebc7a0)

