# pandas 

本质上是一个第三方库，要使用 pandas处理数据，就要先引用：

- pandas常见数据类型： DataFrame 和 Series 二维列表和一维数组

## pandas 当中数据的读取

![img.png](img.png)

- 读文件 read_*
- 生成文件 to_*

### 检查数据类型

通过 dtypes 属性查看每列数据类型：
- dtypes 是 DataFrame 和 Series的属性，无需括号。属性表示数据结构的特征，而方法（如head（））需要括号执行操作

原来文件是 csv 格式，用 pandas 读取之后，就是 pandas 数据格式 ，后面用to_ 方法又输出为新的格式。

- to_excel(path, sheet_name, index)
- info() 用来回去DataFrame信息的摘要

### 数据属性

使用 pandas类型，有一个默认的属性
- 单列选取：DataFrame[单列] 返回 Series。
- 多列选取：DataFrame[[列名1， 列名2]]  返回 DataFrame
- shape 是属性，用于查看数据维度

## 场景筛选

筛取行

- 条件筛选：选取括号 【】 内使用条件表达式（ titanic【‘age’】 》 35），检查 age列值是否大于 35.
- 布尔Series ：表达式输出的是 布尔值 Series（true / false）， 行数与原 DataFrame一致。仅 True 行会被保留。

- isin（）:类似于条件表达式，检查列值是否在给定列表中，若在，返回True， 否则 False
- 筛选逻辑： 通过titianic【‘pclass’】.isin（【2,3】）生成布尔 Series，仅保留为 True的行

- notna() : 是一个检测列表里面是否有空值的函数，没有空值返回 true ，有控制返回 false

同时筛去列和行

- loc【】作用：基于标签（列名、行索引）或条件表达式选取数据。
- 参数规则：loc[行条件，列名]，逗号前是行筛选逻辑，逗号后是列名
- 输出的 是 series

基于特定的位置去选取特定的行和列
- iloc【】 按位置选取
- 基于整数位置索引选取数据。
- 参数规则：iloc【行位置切片，列位置切片】

- - 选取特定的行和列之后，可以对其数据进行修改。


## 数据可视化

文件读取的一些参数：
- index_col=0: 将文件的第0列（）设置为DataFrame的索引。
- parese_dates=True: 将日期列转换为 Timestamp对象，便于时间分析

绘制直线图：

- plot(): 基于DataFrame数据图绘制折线图，索引（datetime）作为横轴，其余各站点都为纵轴
- plt.show(): 显示生成的可视化图表，完成数据的快速视觉检查。

绘制散点图：

- plot.scatter(x= , y= ,alpha= ) 
- x 轴是哪一个数据类容（series）， y 轴是哪一个数据内容。 alpha ，点的透明度是多少

绘制箱线图：

- plot.box() 绘制箱线图，展示各列数据分布（最小值、四分位数、中位数等）
- 适用于空气质量数据。直观比较不同站点数据分布特征（如离散程度，异常值）

### 为每一列数据创建子图

我希望每一列都位于一个单独的子图汇总。

- plot.area(): 绘制面积图
- figsize = (12, 4): 设置图形尺寸。
- subplot = True：plot函数的subplots 参数，为每列数据生成独立子图，以便于分别观察各列数据变化趋势

## 如何从现有列保存新列

- 直接先在变量中添加新列，再用左侧复制就可以了，新列要满足旧列的大小
- 可以列与列之间运算，然后创建新的列
- - 列与列之间的操作都是向量化计算。

如果想要重新修改数据列名，得使用rename（）方法

- rename（）：用于更新行标签列标签
- 字典映射：通过colums 参数传入字典，键为原列名，值为新列名，实现重命名

进行多变量的统计分析

titanic【【‘age’， ‘Fare’】】.mean()
- 这样输出的就是 dataFrame 格式

自定义聚合统计
- 对用不同咧应用不同的统计方法
- agg（）方法，以dataFrame（）格式输出
- 灵活使用统计量


按照列别聚合统计
-![img_1.png](img_1.png)

- 使用groupby（）,把需要分组的那一列填进去

多列分组统计
- 也是使用 groupby（），使用的过程中【 选取 要进行分组的 的列 ，可以是多列】 ,这里会有一个区别，输出的是 dataframegroup类型

分类统计
- 使用 value_counts()函数


## 重塑表格布局

排列顺序
- sorted_value() 使用此方法选取按照某一列进行排序 by = 后面跟列名
- 默认是升序排列，如果要降序排列，就使用 ascending = False


## pandas概述

提供两种类型的数据处理
- Series： 一维数组，可以保存任何数据类型（整数、字符串、python对象）
- DataFrame：二维数据结构，类似于二维表格（有行有列）

创建日期范围的index

- date_range()函数

显示DataFrame的索引或列
- df.index
- df.columns


- 使用to_numpy（）返回基础数据的Nymoy形式，不包含索引或标签
- 去掉了index 和 columns的数据返回 一个ndarray

- Numpy数组对整个数组只有一种数据类型，而pandas DataFrame每一列都可以有不同的数据类型
- 当调用 DataFrame.to_numpy()时，pandas会找到一个能够容纳DataFrame中所有的数据类型Numpy数据类型
- 包含时间戳、浮点数、整数、字符串等不同类型的混合数据，由于数据类型不统一，最终numpy数据的数据类型为object


dataFrame 如何进行转置

- df.T 转置完成

按照axis 对数据进行排序
- sort_index（）
- axis = 0 ，按照行
- axis = 1 ，按照列

按照值来排序
- sort_values()

## 数据的选择

- 只是简单拿出每一列 df【“columns”】 or df.columns ，由 dataFrame数据格式变成了series格式
- 对于 DataFrame,传递切片：会选择匹配的行： data[1:3]，会把第二行和第三行的数据显示出来
- 第二种选择行的方法，也可以根据标签来使用

选择匹配标签的行

- df.loc[dates[0]] 使用 loc[]
- - 要拿出指定的列和行 loc【：，【‘columns’】】

选择表中某一个数据拿出

- at【'行标签'，'列标签’】

根据位置来选定

- df.iloc[]
- iat[]

根据布尔索引来取数据

先用布尔值判断要取的数据，再用数据名称将其取出

copy() 复制变量的方法

## 缺失数据

对于numpy数据类型，np.nan表示缺失数据，默认情况下，缺失数据不包含在计算中

- 去除缺失值的方法dropna（），会把有缺失值的相应行全部去除
- 填补缺失值的方法fillna（），会把有缺失值的空位全部补上
- 判断数据是否是缺失值 isna（）

- 通常进行数据计算的时候，通常会排除缺失数据

- 与具有不同索引或列的另一个Series或DataFrame进行操作是，结果将与索引或列标签对齐。但是也可以进行并移。


- DataFrame.agg() 和 DataFrame.transform() 分别对应用户定义的函数，该函数将为或广播其结果

## 数据连接(合并)

pandas 提供了多种工具，可以轻松地将Series 和 DataFrame 对象组合在一起
- 使用concat() 函数按行方向（垂直方向）连接 pandas对象
- merge（） 函数支持沿特定列的SQL风格连接类型

## 数据分组

分组指的是涉及以下一个或多个步骤的过程：
- 根据某些套件将数据拆分成多个组
- 对每个组独立应用函数
- 将结果组合到数据结构中

- 使用 groupby()函数