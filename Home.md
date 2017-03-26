SealReport的设计是为了终端用户以及特别是报表的设计者，SealReport的目标是使用自叙述文档的方式显示每一个编辑字段。

* 快速开始的指导构建一个可运行的SearReport报表站点。

* SealReport论坛上获取免费的支持，产品信息和使用技巧。

* 报表的执行和web接口可以在TestAndSamples解决方案的代码示例中找到。

## SealReport 概览
![](https://camo.githubusercontent.com/23aea83789ccacb1668804d7eaf399c5a45acb7d/687474703a2f2f7365616c7265706f72742e6f72672f496d616765732f6f766572766965775365616c2e706e67)

主实体: Repository（存储库） and Reports（报表）

这个存储库保存了所有的SealReport管理的实体：数据源，设备和报表。
另外，存储库也包含了额外的设置文件夹（配置和翻译字典）， 试图（用于渲染报表结果），安全（配置和提供器），样式（用于选择基本颜色）。
存储库的根目录在 "C:\ProgramData\Seal Report Repository".

报表由数据源，模型，试图，任务（可选），输出和计划表。报表也可以引用存储库中的试图模板和样式

数据源包含数据库链接的描述，表，关联和列。
模型定义怎样生成结果集和序列（报表图形）根据一条sql语句。
试图是用来生成html文档，使用Razor引擎解析和渲染。
输出和计划表可以定义自动产生报表，如 每天早晨发送邮件。
任务可以定义执行sql的或者脚本的任务。

## 产品组成
Seal Report是由服务器管理应用程序，报表设计应用程序，web服务器和任务调度程序。

* 服务器管理程序：编辑存储库的数据源，设备以及执行管理员任务等。（检查源和报表，发布网站）
* 报表设计程序：编辑和执行报表
* 网站服务器：允许终端用户在发布的网站上编辑和执行报表。
* 任务调度程序：唤起windows任务调度应用在设备上执行。

## 存储库文件夹

* Assemblies: 引用的动态链接库 (*.dll) 被所有的Razor引用.
* Databases: 本地数据库文件的专用文件夹.
* Devices: 用于报表输出的设备配置文件(*.scfx).
* Logs: 每天的日志(*.txt).
* Reports: 报表 (*.srex), 文件和子报表用于发布到web服务器
* Security: 定义用于web报表服务器(Security.xml) 和子文件夹包含安全提供器 (*.cshtml).
* Settings: 服务器配置 (Configuration.xml)和翻译文件 (*.csv).
* Sources: 报表的可用数据源文件 (*.scfx) 
* SpecialFolders: 保存web报表服务器的私有文件专用文件夹
* SubReports: 在数据源的元素中引用的子报表(*.srex)
* Themes: 报表样式管理 (*.cshtml).
* Views: 试图模板 (*.cshtml) 配置相关的js，css和图片资源等

## Seal Report的web接口

web服务器提供简单的接口用于集成到现有的网站

查看API的描述和用例在 http://demo.sealreport.org/WebInterfaceAPI.html

## 报表执行步骤

### Step 1: 执行报表任务，报表按顺序执行从第一个到最后一个.

### Step 2: 并行执行构建模型(一个模型一个线程).
* 每个模型：
* 填充模型的结果表(DataTable)
* 如果有 SQL Source: 构建sql并查询数据库
* 如果没有 SQL Source: 用table source的定义脚本(Defintion Script) 构建表定义和用the table source 'Default Load Script' or the model 'Load Script'中的一个加载
* 构建模型页(Build the model pages): 创建页 (ResultPage) ，包含页表 (ResultTable) 和数据表 (ResultTable) 创建模型概要表 model Summary Table (ResultTable)
* 在结果表中处理所有

* 处理'Cell Script' 为每一个单元格(ResultCell) 在数据表，然后再概要表Summary table.
* 计算序列 (如果涉及到就调用'Cell Script')
* 执行最终排序
* 执行定义在models的'Final Script'.
### Step 3: 递归的渲染报表试图从第一个试图，生成结果

### Step 4: 处理输入结果

* 查看如果没有记录，'Pre Execution Script'要返回'0'或者取消选项
* 在选择的设备上执行输出
* 执行'Post Execution Script'
Seal Report模型图
![](https://camo.githubusercontent.com/81e4ce58bebdbe9e91a24b660b6d54de317d8a74/687474703a2f2f7365616c7265706f72742e6f72672f496d616765732f7365616c436c6173734469616772616d2e706e67)
 
报表的结果类图

![](https://camo.githubusercontent.com/c46bdf2556c9fb33853d894f9c066bd3fc4d1fa3/687474703a2f2f7365616c7265706f72742e6f72672f496d616765732f726573756c74436c6173734469616772616d2e706e67)

存储和安全类图

![](https://camo.githubusercontent.com/94ab79cf6288b59acfafcc4398bc798545dd11a0/687474703a2f2f7365616c7265706f72742e6f72672f496d616765732f7265706f7369746f7279436c6173734469616772616d2e706e67)