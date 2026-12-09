# 116 基于公开出租车轨迹数据的城市出行热点识别与可视化系统-设计展示

> **代码有偿获取 可接受定制 微信联系方式: csbysj2020 或 ACE2487，备注(BS)**

> **完整源码与全套文档 · 在线自助获取 >>> [https://mbd.pub/o/bread/YZaXk5ltZA==](https://mbd.pub/o/bread/YZaXk5ltZA==)**

> **成品页（功能介绍 / 更多选题）>>> [https://bishe.suilang.net/products/taxi-hotspot-lab](https://bishe.suilang.net/products/taxi-hotspot-lab)**

> ![](./qrcode2.jpg)

> ![](./qrcode.jpg)

## 视频

> **点击查看 >>> [https://www.bilibili.com/video/BV1ybCazRE81/](https://www.bilibili.com/video/BV1ybCazRE81/)**

## 项目简介

2026 热门的「时空数据分析 + 城市计算」方向，Django 4.2 + SQLite 真系统。数据来自 NYC TLC 官方开放数据 2025-01：3,523,552 行原始行程清洗后保留 2,860,664 行，全量用于区域小时与 OD 聚合，120,000 行确定性抽样写入 SQLite；官方区域边界经 pyproj 从 EPSG:2263 转为 WGS84 后，用加权 KMeans 划出 12 个热点片区，并以 DBSCAN 作对照（2 簇、16 个噪声区域，轮廓系数 0.145）。系统实现访客/分析员/管理员三级视图层鉴权，热点研判可状态流转与指派负责人，收藏、聚类重算、用户与数据说明均为真 CRUD，登录/聚类/研判/收藏/越权全链路审计。地图与全部图表为服务端静态 SVG，整页截图稳定。上车量最高的片区包括：Penn Station/Madison Sq West、Midtown Center、Times Sq/Theatre District。12 次演示操作由脚本经真实 HTTP 接口集中提交，不直接写库、非伪造。

针对交通类毕业设计常使用模拟数据、结论不可核验的问题，设计并实现了一套基于真实公开数据的城市出行热点识别系统。

系统以纽约市出租车与豪华轿车委员会（TLC）2025-01 官方行程数据为底库，原始 3523552 行经清洗后保留 2860664 行，其中 120000 行确定性抽样写入 SQLite，全量数据用于区域小时流量与 OD 聚合。

区域边界来自 TLC 官方 shapefile，经 pyproj 从 EPSG:2263 转为 WGS84 后得到 265 个区域（其中 263 个含多边形、250 个有上车记录参与聚类）。

本仓库为**设计展示**：包含项目说明、技术架构、实验结果与运行截图；完整源码、任务书、开题报告、毕业论文与使用说明可通过上方链接自助获取，成品页可查看更多选题，也可联系微信咨询定制。

## 功能特性

1. 真实公开数据：NYC TLC 官方 parquet，2025-01 共 3,523,552 行，清洗后 2,860,664 行，逐条请求日志含体积/耗时/SHA256

2. 口径透明：TLC 只有 LocationID 无逐车 GPS，热点为区域级片区；入库 120,000 行抽样、聚合用全量

3. 真实空间分析：pyproj 把 EPSG:2263 转 WGS84，KMeans(样本权重=上车次数) 划 12 个片区，DBSCAN 对照 2 簇/16 噪声

4. 结论由数据现算：轮廓系数 0.145 与对照结论随每次重算更新，不写死宣传语

5. 服务端静态 SVG：NYC 真实区域地图、逐小时折线、行政区热力矩阵、OD 与片区柱状图，截图不空白

6. 三级角色：viewer 只读、analyst 可重算/研判/收藏、admin 管用户与数据说明，越权 403 并写审计

7. 真 CRUD：热点状态流转与负责人指派、收藏视图、用户角色、数据说明条目均可增删改

8. 聚类历史：每次运行保留 k / eps / 轮廓系数 / 对照结论，页面与命令行可重算

9. 全链路审计：登录、聚类运行、片区研判、收藏、角色变更与越权访问全留痕

10. 自动化测试：12 项 Django 测试覆盖角色闸门、CRUD、审计、聚类重算与页面渲染

## 技术架构

| 项目 | 说明 |
| --- | --- |
| 编程语言 | Python 3.8+ |
| 后端框架 | Django 4.2 + SQLite（可切 MySQL） |
| 数据 | NYC TLC 官方开放数据（2025-01）：265 区域 / 2,860,664 行清洗数据 |
| 分析 | scikit-learn KMeans + DBSCAN；pyproj EPSG:2263→WGS84 |
| 端口 | http://127.0.0.1:8916 |
| 演示账号 | viewer / analyst / admin，口令均为 123456 |

## 目录结构

以下为完整交付版的结构（本仓库仅作设计展示）：

```
taxi-hotspot-lab/
├── 任务书/
│   └── 毕业设计任务书.docx
├── 开题报告/
│   └── 毕业设计开题报告.docx
├── 数据/
│   ├── raw/
│   │   ├── clusters.json
│   │   ├── collection_log.json
│   │   ├── daily.json
│   │   ├── green_tripdata_2025-01.parquet
│   │   ├── hourly.json
│   │   ├── od.json
│   │   ├── stats.json
│   │   ├── taxi_zone_lookup.csv
│   │   ├── taxi_zones.zip
│   │   ├── trips.csv
│   │   ├── yellow_tripdata_2025-01.parquet
│   │   └── zones.json
│   └── seed_log.json
├── 最终论文/
│   ├── 图/
│   │   ├── 116-01-dashboard.png
│   │   ├── 116-03-hotspot-detail.png
│   │   ├── 116-05-hourly.png
│   │   ├── 116-06-data-notes.png
│   │   ├── 116-12-run-detail.png
│   │   └── 116-15-audit.png
│   └── 基于公开出租车轨迹数据的城市出行热点识别与可视化系统设计与实现.docx
├── 源码/
│   ├── data/
│   │   └── taxi_hotspot.sqlite3
│   ├── hot/
│   │   ├── management/
│   │   ├── migrations/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── charts.py
│   │   ├── context.py
│   │   ├── models.py
│   │   ├── tests.py
│   │   └── views.py
│   ├── static/
│   └── …
└── …
```

## 数据与实验结论

- 系统采用 scikit-learn KMeans 以区域上车次数为权重划分 12 个热点片区，并用 DBSCAN 作对照：后者在连片密集城区仅得到 2 簇与 16 个噪声区域，轮廓系数为 0.145，说明加权 KMeans 更适合做可解释的片区划分。
- 演示操作 12 次请求均通过真实 HTTP 接口提交并逐条记录。
- 真实公开数据：NYC TLC 官方 parquet，2025-01 共 3,523,552 行，清洗后 2,860,664 行，逐条请求日志含体积/耗时/SHA256
- 口径透明：TLC 只有 LocationID 无逐车 GPS，热点为区域级片区；入库 120,000 行抽样、聚合用全量

## 交付内容

1. 完整 Django 源码（数据加工、聚类、鉴权、审计、静态 SVG）
2. SQLite 库（265 区域 + 120,000 行行程样本 + 12 个热点片区）
3. 任务书与开题报告（Word）
4. 毕业论文（Word 七章制）
5. 系统使用与二次开发说明（Word + md）
6. 20 张截图 + 封面 + 68 秒演示视频

## 常见问题

**数据是真的吗？**

是。数据来自 NYC Taxi and Limousine Commission 官方开放端点，tools/抓取_116Taxi.py 真实下载 Yellow/Green parquet、区域字典与边界 zip，3,523,552 行原始、清洗后 2,860,664 行，每个请求的 URL/HTTP 码/字节数/耗时/SHA256 写在 数据/raw/collection_log.json，统计在 stats.json。

**是逐车 GPS 轨迹吗？**

不是，也不冒充。TLC 公开行程表只有上车/下车区域编号 LocationID，没有车辆级经纬度。本系统的热点是「区域级片区」：用 265 个区域中 263 个含几何、其中 250 个有上车记录的区域重心、以上车次数为权重做聚类；区域边界来自官方 shapefile，经 pyproj 从 EPSG:2263 转为 WGS84 后才画地图。

**为什么要拿 DBSCAN 做对照？**

因为 DBSCAN 在曼哈顿这类连片密集城区会把大片区域连成一簇，本数据只得到 2 簇与 16 个噪声区域；加权 KMeans 能给出 12 个可解释片区，轮廓系数 0.145。两种方法的参数与指标都写进运行记录，结论由本次数据现算。

**入库只有 120,000 行，其余数据呢？**

SQLite 只存确定性抽样的真实行程行，便于学生机器快速运行；小时流量、OD 走向、热力矩阵和热点聚类都用清洗后的 2,860,664 行全量数据在加工阶段完成，结果再入库。抽样方式在页面数据说明、论文与说明文档中一致披露。

**演示的研判和收藏是伪造的吗？**

不是。业务数据来自官方开放文件；研判、收藏、聚类重算与越权尝试这 12 次操作由 tools/seed_116.py 经真实 HTTP 接口集中提交，不直接写库，逐条记录在 数据/seed_log.json，并在文档中如实说明。

**能不能直接跑起来？**

可以。cd 源码 && pip install -r requirements.txt && python manage.py migrate && python manage.py ingest && python manage.py runserver 0.0.0.0:8916，打开 http://127.0.0.1:8916；演示账号 viewer / analyst / admin，口令均为 123456。ingest 只读本地文件，不需要联网。

## 截图

![](./01.png)
![](./02.png)
![](./03.png)
![](./04.png)
![](./05.png)
![](./06.png)
![](./07.png)
![](./08.png)
![](./09.png)
![](./10.png)
![](./11.png)
![](./12.png)
![](./13.png)
![](./14.png)
![](./15.png)
![](./16.png)
![](./17.png)
![](./18.png)
![](./19.png)
![](./20.png)
