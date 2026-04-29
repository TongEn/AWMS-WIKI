# 《Report Json》

# **基于UI2.0的DEFAULT分支的报表配置文件说明**

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0.0.0 | Danny | 2025.11.24 |

# 1、每个12.1打印/12.3导出的报表，对应一个Json配置文件，内含相关简单的格式配置

# 2、RedisKey：业务+仓+报表名 ，如：SUPERMARKET:KKDC:PRINTREPORT:3302 【KK业态+KKDC仓：3302报表】，这就是RedisKey

## 1、报表基础配置

| 屬性  | 屬性名稱 | 預設值 | 說明  |
| --- | --- | --- | --- |
| S_INDTNO | 业态  |     |     |
| S_COMPANYNO | 仓编号 |     |     |
| N_COMPANYNAME | 仓名称 |     | 有些报表要显示仓名称 |
| I_PRINTREPORTNAME | 报表编号 |     | (IT内部PK编号，数字） |
| N_PRINTREPORTNAME | 物流报表编号 |     | 物流规格编号，有些报表会显示这个 |
| msgID | 仓名称的字典 |     | 有些报表要显示仓名称 |
| I_REPORTTYPE |     |     | 12.1/12.3的查询条件 |
| I_REPORTMODULE |     |     |     |
| I_GROUPCOL | 表头栏位数量 | 0   | 默认是0 |
| N_PAGETAIL | 页脚声明 |     | 详见特殊格式转换说明 |
| S_RPTFILENAME | 水晶报表模板名称 |     |     |
| IsAutoLayout | 是否使用自动排版 | true |     |
| GroupColInLine | 表头一行几列 | 3   |     |
| DetailBottomLine | 明细区底部的直线类型 | SingleLine | NoLine、SingleLine、DoubleLine、  DashLine、DotLine |
| LineThickness | DetailBottomLine这直线时，可以设置线宽 | 10  |     |
| Decorators | 报表处理逻辑 |     | 就是方法名称 |
| childrens | 栏位具体说明 |     | 见下方明细说明 |
| IsShowDcName | 是否顯示物流中心簡稱 | true |     |
|     |     |     |     |

## 2、报表栏位明细配置说明

| 屬性  | 屬性名稱 | 預設值 | 說明  |
| --- | --- | --- | --- |
| S_COLNO | 栏位编码 |     | 后台返回的栏位编码，逐一对应 |
| msgID | 栏位字典ID |     |     |
| L_WIDTH | 栏位宽度 | 1100 |     |
| L_HEIGHT | 栏位高度 | 300 |     |
| T_HEIGHT | 栏位标题的高度 | 300 |     |
| T_FORMAT | 内容格式化声明 |     | 详见特殊格式转换说明 |
| S_RPTFILENAME | 水晶报表模板名称 |     |     |
| Align | 内容对齐模式 | DefaultAlign | DefaultAlign,   LeftAlign,   HorizontalCenterAlign,   RightAlign, |
| T_Align | 标题内容对应模式 | DefaultAlign | 同Align |
| I_DISPLAY | 是否显示 | true |     |
| colModeNo | 类型编号 | 100(字符串) | 100：原样显示  200：显示整数  202：显示2位小数  203：显示3位小数  204：显示4位小数  300：日期时间  310：日期  x:y：将栏位的值转换成长(x) 宽(y)的二维码，默认是266×266，直接使用【：】 |
| SpecValue | 特殊栏位处理 |     | 如：把Request中的值，做为数据源 |
| vIsEnter | 栏位是否自动换行 | true | 不换行，超边界会被裁 |
| MarginWidth | 明细栏位之间的间隔 | 10  |     |
| IsAutoLayout | 栏位自动排版 | true |     |
| HeaderFontSize | 標題 字體大小 | 10  |     |
| FontSize | 明細 字體大小 | 9   |     |

## 3、特殊格式转换说明

#### 以{格式}，会对栏位/页脚等值进行格式化处理，可以使用多个{格式}进行动态串接字符；

| 编码  | 说明  | 例子  |
| --- | --- | --- |
| C码  | {C:栏位编码} => 栏位名称 | {C:S_OWNERNO} => 货主编号 |
| R码  | {R:栏位编码} => 栏位值（只对Request的字段生效） | {R:S_COMPANYNO} => KKDC |
| S码  | {S:数字} => 数字\*空格 | {S:10} => '10个空格符（小写、半角）' |
| L码  | {L:数字} => 数字\*\[\_\] | {L:10} => '10个下划线（小写、半角）' |
| J码  | {J:COL1,COL2….}=>把多个栏位的值串在一起用\[,\]连接 | {J:S_PRODUCTNO,L_QTY}=>X0001,120 |
| M码  | {M:COL,SplitChar,Number}=>特殊栏位根据Split取COL栏位值中的第Number位 | {M:L_QTY,/,2}=>L_QTY的值是一个由\[/\]串成的字符串，取\[2\]这个子串 |
| P码  | {P:col1/col2…,val1/val2,msgID} | 根据winform的条件栏位取值，决定当前的字典 |