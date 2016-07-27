## Welcome to **Pokemine**!
> Based on the most popular map service of the world, Bring you unprecedented experience, Save you from sea of bitterness, Remeet kawayi Pokémon.

### Q: Finally! Tell me how to use it! Couldn't found Pokémon I will die... Run out of Poké Ball... No gyms nearby...

### A:
> * View in browser (Caution for mobile devices: need lots of cellular data)
>   * Find area you wanna view from [map](https://github.com/thelostthing/Pokemine/tree/master/map)
>   * Open url provided by README.md
>
> * View in GoogleMaps with mobile devices
>   * Apply for view permission: https://github.com/thelostthing/Pokemine/issues/1
>     * For example: mike@gmail.com Suzhou-Jiangsu-GreaterChina view
>     * Worry about privacy? Create a new Google account is fine
>   * Install and open GoogleMaps, login with the Gmail you applied for permission
>   * Open **Your Places**, choose **Maps** tab, you will find map named like **Pokemine@..** , choose it

<br>

### Q: 我发现了地图上没有的 补给站/道馆, 怎样添加到地图上, 让大家都能看到 (我想修改地图上的某个点/我想删除地图上多余的点)

### A:
> * 访问https://github.com/thelostthing/Pokemine/issues/1 申请edit权限
>   * 例如: mike@gmail.com Suzhou-Jiangsu-GreaterChina edit
>   * Worry about privacy? Create a new Google account is fine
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
> * 删除 table_ingress_pure.csv 里无用的列, 最后另存为 **table_ingress.csv**
>   * 必须保留的列: _id, name, lat, long
>     * 如果制作的地图区域位于中国大陆, 必须保留的列: _id, name, lat, long, gcjlat, gcjlong
>   * 建议保留的列: _id, name, lat, long, gcjlat, gcjlong, image, pid
>   * 建议增加的列: note

> ***
> * 浏览器打开 https://www.google.com/maps/d/ 并登录
>   *  担心地图分享后泄漏Gmail? Create a new Google account is fine
> * 点击 **+ CREATE A NEW MAP**
>   * 建议使用统一的地图命名规范:
>     * **Map title**: Pokemine@Suzhou-Jiangsu-GreaterChina
>       * Pokemine@市-省-国, 建议使用无争议的地理名, 方便Pokemine按地理分类地图
>         * 如果区域的portal数据超过[10000条上限](https://support.google.com/mymaps/answer/3370982?hl=zh-Hans), 可以分割到不同的 Google My Maps 地图, 命名为: Pokemine@子区域-市-省-国
>     * **Description**: Unoffical Pokemon GO map
>       * 可以附上您的社交ID, 结识更多该区域的Pokemine使用者: Unoffical Pokemon GO map. Created by Doge R.R. Martin, Twitter@ohMyCutieImp
> * 点击 **Add layer**
>   * 建议使用统一的图层命名规范:
>     * **补给站**: Pokestops@Suzhou
>       * Pokestops@市 或 Pokestops@子区域 , 使用地图命名里的最小地理区域
>     * **道馆**: Gyms@Suzhou
>       * Gyms@市 或 Gyms@子区域 , 使用地图命名里的最小地理区域
> * 新的 Pokestops@.. 图层 点击**Import**
>   * 导入 **table_ingress.csv**
>     * 纬度: lat; 经度: long; title for the placemarks: name
>       * 如果制作的地图区域位于中国大陆, 纬度: gcjlat; 经度: gcjlong
>     * 如果图层的portal数据超过[2000条上限](https://support.google.com/mymaps/answer/3370982?hl=zh-Hans), 可以把 **table_ingress.csv** 分割到不同的csv, 分别导入各自的图层
>       * 不需要分割太细, 防止超出图层数量限制, 每个图层在考虑地理范围后, 尽量含1000条以上的数据
>       * 如果按子区域分割, 建议的图层命名规范:
>         * Pokestops@Kunshan-Suzhou
>           * Pokestops@子区域-地图命名里的最小地理区域
>       * 如果按东南西北分割, 建议的图层命名规范:
>         * Pokestops@Suzhou.north
>           * Pokestops@地图命名里的最小地理区域.方位
>       * 或者:
>         * Pokestops@Kunshan.north-Suzhou
>           * Pokestops@子区域.方位-地图命名里的最小地理区域
>     * **table_ingress.csv** 或 其分割文件 导入后, 鼠标悬停图层里的 **All items**, 点击右边出现的图标, 编辑样式
>       * 建议的Pokestops图层样式规范:
>         * **Color**: 蓝色 RGB(11, 169, 204)
>         * **Icon shape**: 圆形
> * 新的 Gyms@.. 图层 点击**Import**
>   * **table_ingress.csv** 只保留道馆的数据, 然后导入
>     * 不知道哪些数据是道馆? 保留任意一条数据, 然后导入
>       * 必须导入数据, 用来维持图层的数据结构
>     * 道馆相对较少, 一般一个图层足够, 如果数量超出图层限制, 建议的图层命名规范 参考 补给站的图层命名规范
>     * 导入数据后, 鼠标悬停图层里的 **All items**, 点击右边出现的图标, 编辑样式
>       * 建议的Gyms图层样式规范:
>         * **Color**: 白色 RGB(255, 255, 255)
>         * **Icon shape**: 地图标记 (默认图标)
> * 在图层列表里, 鼠标长按图层名可拖拽图层, 改变层级, 将Gyms图层拖拽到图层列表底部
>   * 图层列表里, 越靠后, 层级越高
> * 接下来点 **Share** 设置分享
>   * **Anyone who has the link can view** 右边点 **Change...**
>     * 推荐选择 **On - Anyone with the link**
>     * **Access** 推荐选择 **Can view**
>   * 不推荐勾选 **Prevent editors from changing access and adding new people**

> ***
> * 终于做完了这个区域的基础地图, 您可以自用, 或者分享给我们, 让所有Pokemine使用者来完善地图
>   * 在https://github.com/thelostthing/Pokemine/issues/3 告诉我们, 建议格式:
>     * Pokemine@Suzhou-Jiangsu-GreaterChina https://drive.google.com/open?id=1H-d9GXlf7ZAKYGPDeT_DkIKFjkg&usp=sharing
>   * 或者clone项目, 仿照 map/GreaterChina/Jiangsu/Suzhou/README.md 添加地图, 然后 [Request pull](https://github.com/thelostthing/Pokemine/pulls)
>     * [Using pull requests](https://help.github.com/articles/using-pull-requests)