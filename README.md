因为本人比较喜欢`Bing`的每日一图，在树莓派4b上也使用[1panel](https://github.com/1Panel-dev/1Panel)部署了每天下载的脚本，`1080p`与`4k`分别下载，目前已经正常运行一年有余，现在拿出来进行分享
本项目有三个部分组成，`Csharp`，`Python`和`Check_shell`，第一个是编译为单个可执行文件，配合定时任务在本地获取图片，第二个是在发现计划任务执行错误或者忘记执行时，补漏用，最后一个是在树莓派上直接运行的脚本，检查是否存在遗漏
## Bing 每日一图 · 最近 7 天

<!-- bing-daily:start -->
<!-- bing-date: 2026-12-27 -->

<table>
<thead><tr><th scope="col">日期</th><th scope="col">US</th><th scope="col">CN</th><th scope="col">JP</th></tr></thead>
<tbody>
<tr><th scope="row">2026-12-27</th><td><a href="https://www.bing.com/th?id=OHR.GreenlandAurora_EN-US2568210084_1920x1080.jpg"><img src="assets/bing-week/d1efa9e52210462c4a27.jpg" alt="US 2026-12-27 · Aurora borealis over Ilulissat, Greenland" width="224"></a><br>Aurora borealis over Ilulissat, Greenland<br><a href="https://www.bing.com/th?id=OHR.GreenlandAurora_EN-US2568210084_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.GreenlandAurora_EN-US2568210084_UHD.jpg">4K 原图</a><br><sub>© nevereverro/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.GreenlandAurora_ZH-CN4310467098_1920x1080.jpg"><img src="assets/bing-week/d1efa9e52210462c4a27.jpg" alt="CN 2026-12-27 · 北极光，伊卢利萨特上空，格陵兰岛" width="224"></a><br>北极光，伊卢利萨特上空，格陵兰岛<br><a href="https://www.bing.com/th?id=OHR.GreenlandAurora_ZH-CN4310467098_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.GreenlandAurora_ZH-CN4310467098_UHD.jpg">4K 原图</a><br><sub>© nevereverro/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.GreenlandAurora_JA-JP2581286981_1920x1080.jpg"><img src="assets/bing-week/d1efa9e52210462c4a27.jpg" alt="JP 2026-12-27 · イルリサット上空に広がるオーロラ、グリーンランド" width="224"></a><br>イルリサット上空に広がるオーロラ、グリーンランド<br><a href="https://www.bing.com/th?id=OHR.GreenlandAurora_JA-JP2581286981_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.GreenlandAurora_JA-JP2581286981_UHD.jpg">4K 原图</a><br><sub>© nevereverro/Getty Images</sub></td></tr>
<tr><th scope="row">2026-12-26</th><td><a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_EN-US7703222038_1920x1080.jpg"><img src="assets/bing-week/6b91d32cfb583b9f1d5f.jpg" alt="US 2026-12-26 · Peak District National Park, Derbyshire, England" width="224"></a><br>Peak District National Park, Derbyshire, England<br><a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_EN-US7703222038_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_EN-US7703222038_UHD.jpg">4K 原图</a><br><sub>© Pete Rowbottom/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_ZH-CN5725497492_1920x1080.jpg"><img src="assets/bing-week/6b91d32cfb583b9f1d5f.jpg" alt="CN 2026-12-26 · 峰区国家公园，德比郡，英格兰" width="224"></a><br>峰区国家公园，德比郡，英格兰<br><a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_ZH-CN5725497492_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_ZH-CN5725497492_UHD.jpg">4K 原图</a><br><sub>© Pete Rowbottom/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_JA-JP2281790754_1920x1080.jpg"><img src="assets/bing-week/6b91d32cfb583b9f1d5f.jpg" alt="JP 2026-12-26 · ピーク・ディストリクト国立公園、ダービーシャー州、イングランド" width="224"></a><br>ピーク・ディストリクト国立公園、ダービーシャー州、イングランド<br><a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_JA-JP2281790754_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.DerbyshireSnow_JA-JP2281790754_UHD.jpg">4K 原图</a><br><sub>© Pete Rowbottom/Getty Images</sub></td></tr>
<tr><th scope="row">2026-12-25</th><td><a href="https://www.bing.com/th?id=OHR.LittleReindeer_EN-US1060802126_1920x1080.jpg"><img src="assets/bing-week/e4797d22f67bfb7a4356.jpg" alt="US 2026-12-25 · Reindeer in winter, Lapland, Finland" width="224"></a><br>Reindeer in winter, Lapland, Finland<br><a href="https://www.bing.com/th?id=OHR.LittleReindeer_EN-US1060802126_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.LittleReindeer_EN-US1060802126_UHD.jpg">4K 原图</a><br><sub>© Oliver Borchert/Shutterstock</sub></td><td><a href="https://www.bing.com/th?id=OHR.LittleReindeer_ZH-CN2132257653_1920x1080.jpg"><img src="assets/bing-week/e4797d22f67bfb7a4356.jpg" alt="CN 2026-12-25 · 冬日里的驯鹿，拉普兰大区，芬兰" width="224"></a><br>冬日里的驯鹿，拉普兰大区，芬兰<br><a href="https://www.bing.com/th?id=OHR.LittleReindeer_ZH-CN2132257653_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.LittleReindeer_ZH-CN2132257653_UHD.jpg">4K 原图</a><br><sub>© Oliver Borchert/Shutterstock</sub></td><td><a href="https://www.bing.com/th?id=OHR.LittleReindeer_JA-JP1667260639_1920x1080.jpg"><img src="assets/bing-week/e4797d22f67bfb7a4356.jpg" alt="JP 2026-12-25 · 冬のトナカイ、ラップランド地方、フィンランド" width="224"></a><br>冬のトナカイ、ラップランド地方、フィンランド<br><a href="https://www.bing.com/th?id=OHR.LittleReindeer_JA-JP1667260639_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.LittleReindeer_JA-JP1667260639_UHD.jpg">4K 原图</a><br><sub>© Oliver Borchert/Shutterstock</sub></td></tr>
<tr><th scope="row">2026-12-24</th><td><a href="https://www.bing.com/th?id=OHR.SantaStockings_EN-US6378140542_1920x1080.jpg"><img src="assets/bing-week/aa66cd8e2a3afa2818cc.jpg" alt="US 2026-12-24 · Snow globes at a Christmas market in Salzburg, Austria" width="224"></a><br>Snow globes at a Christmas market in Salzburg, Austria<br><a href="https://www.bing.com/th?id=OHR.SantaStockings_EN-US6378140542_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SantaStockings_EN-US6378140542_UHD.jpg">4K 原图</a><br><sub>© George Pachantouris/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.SantaStockings_ZH-CN9883648008_1920x1080.jpg"><img src="assets/bing-week/aa66cd8e2a3afa2818cc.jpg" alt="CN 2026-12-24 · 圣诞集市上的雪花球，萨尔茨堡，奥地利" width="224"></a><br>圣诞集市上的雪花球，萨尔茨堡，奥地利<br><a href="https://www.bing.com/th?id=OHR.SantaStockings_ZH-CN9883648008_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SantaStockings_ZH-CN9883648008_UHD.jpg">4K 原图</a><br><sub>© George Pachantouris/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.SantaStockings_JA-JP7101901944_1920x1080.jpg"><img src="assets/bing-week/aa66cd8e2a3afa2818cc.jpg" alt="JP 2026-12-24 · ザルツブルクのクリスマスマーケットに並ぶスノードーム、オーストリア" width="224"></a><br>ザルツブルクのクリスマスマーケットに並ぶスノードーム、オーストリア<br><a href="https://www.bing.com/th?id=OHR.SantaStockings_JA-JP7101901944_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.SantaStockings_JA-JP7101901944_UHD.jpg">4K 原图</a><br><sub>© George Pachantouris/Getty Images</sub></td></tr>
<tr><th scope="row">2026-12-23</th><td><a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_EN-US6050853867_1920x1080.jpg"><img src="assets/bing-week/a6703c7406ebad3d4b2d.jpg" alt="US 2026-12-23 · The Dome restaurant in Edinburgh, Scotland" width="224"></a><br>The Dome restaurant in Edinburgh, Scotland<br><a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_EN-US6050853867_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_EN-US6050853867_UHD.jpg">4K 原图</a><br><sub>© Chris Mitchell Photography/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_ZH-CN6209444620_1920x1080.jpg"><img src="assets/bing-week/a6703c7406ebad3d4b2d.jpg" alt="CN 2026-12-23 · 穹顶餐厅，爱丁堡，苏格兰" width="224"></a><br>穹顶餐厅，爱丁堡，苏格兰<br><a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_ZH-CN6209444620_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_ZH-CN6209444620_UHD.jpg">4K 原图</a><br><sub>© Chris Mitchell Photography/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_JA-JP6913335352_1920x1080.jpg"><img src="assets/bing-week/a6703c7406ebad3d4b2d.jpg" alt="JP 2026-12-23 · エディンバラのレストラン「ザ・ドーム」、スコットランド" width="224"></a><br>エディンバラのレストラン「ザ・ドーム」、スコットランド<br><a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_JA-JP6913335352_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.EdinburghHoliday_JA-JP6913335352_UHD.jpg">4K 原图</a><br><sub>© Chris Mitchell Photography/Getty Images</sub></td></tr>
<tr><th scope="row">2026-12-22</th><td><a href="https://www.bing.com/th?id=OHR.HolidayNeddick_EN-US2663088849_1920x1080.jpg"><img src="assets/bing-week/5598ff6091cc861f8f23.jpg" alt="US 2026-12-22 · Holiday lights on Cape Neddick Light in York, Maine" width="224"></a><br>Holiday lights on Cape Neddick Light in York, Maine<br><a href="https://www.bing.com/th?id=OHR.HolidayNeddick_EN-US2663088849_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.HolidayNeddick_EN-US2663088849_UHD.jpg">4K 原图</a><br><sub>© DenisTangneyJr/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.KunmingSolstice_ZH-CN2654615633_1920x1080.jpg"><img src="assets/bing-week/f29a4c5970a78ced8d09.jpg" alt="CN 2026-12-22 · 七孔桥，昆明湖，颐和园，北京，中国" width="224"></a><br>七孔桥，昆明湖，颐和园，北京，中国<br><a href="https://www.bing.com/th?id=OHR.KunmingSolstice_ZH-CN2654615633_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.KunmingSolstice_ZH-CN2654615633_UHD.jpg">4K 原图</a><br><sub>© bingdian/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.HolidayNeddick_JA-JP6725330333_1920x1080.jpg"><img src="assets/bing-week/5598ff6091cc861f8f23.jpg" alt="JP 2026-12-22 · : クリスマスのイルミネーションに彩られたケープ・ネディック灯台、ヨーク、メイン州、アメリカ" width="224"></a><br>: クリスマスのイルミネーションに彩られたケープ・ネディック灯台、ヨーク、メイン州、アメリカ<br><a href="https://www.bing.com/th?id=OHR.HolidayNeddick_JA-JP6725330333_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.HolidayNeddick_JA-JP6725330333_UHD.jpg">4K 原图</a><br><sub>© DenisTangneyJr/Getty Images</sub></td></tr>
<tr><th scope="row">2026-12-21</th><td><a href="https://www.bing.com/th?id=OHR.KunmingSolstice_EN-US5747347508_1920x1080.jpg"><img src="assets/bing-week/f29a4c5970a78ced8d09.jpg" alt="US 2026-12-21 · The Seventeen-Arch Bridge over Kunming Lake in Beijing Summer Palace, China" width="224"></a><br>The Seventeen-Arch Bridge over Kunming Lake in Beijing Summer Palace, China<br><a href="https://www.bing.com/th?id=OHR.KunmingSolstice_EN-US5747347508_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.KunmingSolstice_EN-US5747347508_UHD.jpg">4K 原图</a><br><sub>© bingdian/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.BNPsunrise_ZH-CN2905271043_1920x1080.jpg"><img src="assets/bing-week/c9ff284242a58a8aa1cd.jpg" alt="CN 2026-12-21 · 梦莲湖，班夫国家公园，加拿大" width="224"></a><br>梦莲湖，班夫国家公园，加拿大<br><a href="https://www.bing.com/th?id=OHR.BNPsunrise_ZH-CN2905271043_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.BNPsunrise_ZH-CN2905271043_UHD.jpg">4K 原图</a><br><sub>© sara_winter/Getty Images</sub></td><td><a href="https://www.bing.com/th?id=OHR.KunmingSolstice_JA-JP6531087765_1920x1080.jpg"><img src="assets/bing-week/f29a4c5970a78ced8d09.jpg" alt="JP 2026-12-21 · 北京の頤和園にある昆明湖に架かる十七孔橋、中国" width="224"></a><br>北京の頤和園にある昆明湖に架かる十七孔橋、中国<br><a href="https://www.bing.com/th?id=OHR.KunmingSolstice_JA-JP6531087765_1920x1080.jpg">1080p</a> · <a href="https://www.bing.com/th?id=OHR.KunmingSolstice_JA-JP6531087765_UHD.jpg">4K 原图</a><br><sub>© bingdian/Getty Images</sub></td></tr>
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

