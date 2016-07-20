## 欢迎使用**Pokemine**!
> 借助于世界上应用最广泛的地图平台, 为您提供前所未有的使用体验, 带您脱离苦海, 重见小精灵.

### Q: 快! 告诉我怎么用, 找不到小精灵我要死了... 没有精灵球我要... 找不到道馆...

### A:
> * 只是看看网页版 (需大量流量, 移动设备慎用)
>   * 从 [map](https://github.com/thelostthing/Pokemine/tree/master/map) 找到您想查看的区域
>   * 在浏览器打开 README.md 提供的链接即可
>
> * 想在移动设备上用 GoogleMaps 查看
>   * 访问https://github.com/thelostthing/Pokemine/issues/1 申请view权限
>     * 例如: mike@gmail.com Suzhou-Jiangsu-GreaterChina view
>     * 担心隐私? 可以注册个新的Google帐号
>   * 移动设备安装并打开 GoogleMaps, 切换至申请权限的帐号
>   * 打开 Your Places 功能, 选择 Maps 标签, 如果权限申请通过, 会看到 Pokemine@.. 字样的地图, 选择即可

<br>

### Q: 我发现了地图上没有的 补给站/道馆, 怎样添加到地图上, 让大家都能看到 (我想修改地图上的某个点/我想删除地图上多余的点)

### A:
> * 访问https://github.com/thelostthing/Pokemine/issues/1 申请edit权限
>   * 例如: mike@gmail.com Suzhou-Jiangsu-GreaterChina edit
>   * 担心隐私? 可以注册个新的Google帐号
> * 移动设备安装并打开 Google My Maps, 切换至申请权限的帐号
> * 打开 Shared with me 功能, 如果权限申请通过, 会看到 Pokemine@.. 字样的地图
> * 阅读https://support.google.com/mymaps/answer/6344055?hl=zh-Hans 了解如何使用 Google My Maps
>   * 添加新点时, 只需填写名字(name)并选择正确的图层(Layer)
>     * 道馆选择 Gyms@.. 图层
>     * 补给站选择 Pokestops@.. 图层
>       * 如果发现多个 Pokestops@.. 图层, 没关系, 返回主界面, 点击底部, 一个个单选图层, 确定要添加的补给站位置的所属图层, 重新添加补给站, 选择那个图层
>         * 这是由于https://support.google.com/mymaps/answer/3370982?hl=zh-Hans 如果某个区域补给站数量超出限制, 则需要按子区域来划分图层
>   * 请勿随意修改地图的其他信息, 比如 删除 地图/图层, 修改 地图/图层 名字信息, 等等.

<br>

### Q: 我想申请添加某个区域

### A:
> https://github.com/thelostthing/Pokemine/issues/2

<br>

### Q: 拿到某个区域地图的edit权限后, 我可以把地图分享给其他玩家吗

### A:
> 当然可以!
> * 浏览器打开https://www.google.com/maps/d/ 使用申请权限的帐号登录
> * 在 SHARED 标签下找到并打开地图
> * 选择左侧图层上方的Share, 在 Sharing Settings 对话框下半部分, 输入Gmail, 选择view或edit权限, 点击Send即可
>   * Sharing Settings 对话框里的其他配置默认即可, **请勿随意改动**
>   * **一般授予view权限即可**, 要想授予edit权限, 保证对方**可信且有edit需求**
>
> * 没看明白? https://support.google.com/mymaps/answer/3024935?hl=zh-Hans
> * 想在移动端操作? [在 Google 云端硬盘中管理地图](https://support.google.com/mymaps/answer/6138031?hl=zh-Hans)

<br>

### Q: 我想贡献某个区域的基础地图

### A:
> **感谢您!** 下面的步骤将给您详细的指引, 一步步给众多Pokemon训练师们带来光明.

> 主要步骤:  ① 获取区域内所有 ingress portal 数据; ② 清理, 格式化, 分割 数据; ③ 导入 Google My Maps; ④ 分享至 Pokemine项目.

> 为什么要获取ingress的portal数据? Pokemon GO 的补给站和道馆直接来自ingress的portal, 哪些portal变成道馆得由各地玩家手动添加至Pokemine [参考](https://www.reddit.com/r/pokemongo/comments/4rm9rt)

> ***
> * 下载([地址1](http://blog.hydjan.com/portalsmap) [地址2](http://www.coolapk.com/apk/com.hydjan.portalsmap))并安装Android应用 Portal Map
> * 打开 Portal Map, 设置界面 Sign In Ingress, 使用Ingress帐号登录
>   * **注意!** 使用此类应用违反 [ingress ToS](https://www.ingress.com/terms), 建议Ingress玩家注册个新帐号
>     * 太懒不想注册新帐号, 使用常用帐号登录会被ban吗? 正常使用不会 [参考1](https://www.reddit.com/r/Ingress/comments/4mktz7/can_you_be_banned_for_using_iitc) [参考2](http://iitc.jonatkins.com/?page=faq#ban)
>     * 持有多个帐号同样违反 ingress Tos, 建议新帐号选择同一阵营 且 仅用于获取portal数据
>   * 如果制作的地图区域位于中国大陆, 设置界面勾选 Fix Map Drift (China)
> * 在 Portal Map 主界面, 移动到要制作的地图区域, 刷新获得当前区域所有portal数据
>   * 刷新太慢? 建议一次只刷新一小块区域
>   * 区域形状不规则? 首先保证获取当前区域的portal数据, 获取一些其它区域的portal数据没关系, 稍候将清理数据
> * 将 ingress portal 数据库文件 /sdcard/android/database/ingress.db 拷贝到电脑

> ***
> * 电脑[下载](http://sqlitebrowser.org)并安装 DB Browser for SQLite(DB4S)
> * 使用DB4S打开ingress.db, 导出数据库表ingress至csv文件, 假设为 table_ingress_original.csv
> * 使用常用办公软件打开 table_ingress_original.csv
>   * 电脑没有合适的csv处理软件? 推荐使用 [LibreOffice](https://www.libreoffice.org/download/libreoffice-fresh)
> * 对 table_ingress_original.csv 的 Latitude列 和 Longitude列 分别排序, 行首或行末的数据即为区域边缘的点, 在 Portal Map 主界面搜索 name列 确定位置, 删除区域外的数据, 最后另存为 table_ingress_pure.csv
>   * 区域形状复杂? 地图看得眼花? 就是太懒? 可以使用 [反向地理编码服务](https://zh.wikipedia.org/wiki/%E5%9C%B0%E7%90%86%E7%BC%96%E7%A0%81#.E5.8F.8D.E5.90.91.E5.9C.B0.E7.90.86.E7.BC.96.E7.A0.81.E6.9C.8D.E5.8A.A1) 推荐 https://www.doogal.co.uk/BatchReverseGeocoding.php
>     * 使用说明:
>       * **Input**: table_ingress_original.csv 里 Latitude列 和 Longitude列 的数据
>       * **Input is**: Lat/longs (e.g. 53.702245,-2.418301)
>       * **Output as**: Formatted address
>       * **Output as**: Formatted address
>       * **Language**: English
>       * 接着点击 **Reverse geocode**
>       * 点击 **Download** 下载处理结果 locations.csv
>     * 将 locations.csv 合并到 table_ingress_original.csv 里, 搜索地名, 即可迅速清理数据

> ***
> * 浏览器打开 https://www.google.com/maps/d/ 并登录
>   *  担心地图分享后泄漏Gmail? 可以注册个新的Google帐号
> * 点击 **+ CREATE A NEW MAP**
>   * 建议使用统一的地图命名规范:
>     * **Map title**: Pokemine@Suzhou-Jiangsu-GreaterChina
>       * Pokemine@市-省-国, 建议使用无争议的地理名, 方便Pokemine按地理分类
>         * 如果区域的portal数据超过[10000条上限](https://support.google.com/mymaps/answer/3370982?hl=zh-Hans), 可以分割到不同的 Google My Maps 地图, 命名为: Pokemine@子区域-市-省-国
>     * **Description**: Unoffical Pokemon GO map
>       * 可以加上您的社交ID, 结识更多该区域的Pokemine使用者: Unoffical Pokemon GO map. Created by Doge R.R. Martin, Twitter@ohMyCutieImp