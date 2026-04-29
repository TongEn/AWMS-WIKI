# 《Report Base》

#### 1、每个报表都有授权编号，在15.5、15.6配置，不配置就不能打印（直接问Tong加新的报表授权编号）

#### 2、12.1的【报表名称下拉框】，是在【登录时】由SystemFlag这个后台Pns加入的（也是问Tong怎么去加这个）；  
3、12.1的查询按钮，呼叫后台【Token：2301】，若要新加报表，就要在这个【2301】去增加报表的资料，也就是12.1的一条记录（Kevin负责）；  
4、12.1的记录中，有一个关键的Token，这个就是【打印】直接呼叫的真正的数据后台Pns；  
5、假设新增报表编号为：1234，去【1201_PrintReportForm.xlsx】配置这个新报表的栏位；  
6、所有新增的条件栏位，display=0  
7、栏位要按钮【规格书】要求，去设置xlsx文件，相当于把所有报表，关联的所有的栏位，全部放在xlsx文件里面，【icon display module】就是放的新的报表编号  
8、点打印，就拿【3】的Token去呼叫Pns，资料成功之后，会存到Redis当中，并返回一个RedisKey给到UI，UI会记住，  
同时弹出新的【Url打印地址】并把RedisKey也做为参数，传给Printer.aspx?request=...xxxxx&Rediskey=23423424354aas564  
http://192.168.1.131:558/printer.aspx?Version=2.0&S_INDTNO=SUPERMARKET&account=KKDCmoci&S_EMPLOYEENO=moci&N_EMPLOYEENAME=moci&I_LANG=1&N_LICENSECODE=1015757147911KKDCmoci&N_DEPARTMENT=%E5%85%AC%E5%85%B1%E9%97%9C%E4%BF%82%E4%BA%8B%E5%8B%99%E8%99%95&EMPSTATUS=&TIMESCAPE=1750753507828&TIMEUI=24%2F06%2F2025%2016%3A25%3A07.828&ReportAuthList=3301%2C3302%2C3401%2C4301%2C4401%2C4402%2C4404%2C4801%2C4802%2C6101%2C6201%2C6202%2C6203%2C6204%2C6301%2C6401%2C6402%2C6403%2C7101%2C7201%2C7301%2C7401%2C7501%2C71001%2C9201%2C9401%2C9402%2C9403%2C10101%2C10202%2C10401%2C10402%2C1831%2C1833%2C1621&ExportAuthList=3301%2C3401%2C4301%2C4401%2C4801%2C4802%2C6201%2C6202%2C6203%2C6301%2C6401%2C6402%2C6403%2C7101%2C7201%2C71001%2C7301%2C7401%2C7501%2C9201%2C9401%2C9402%2C9403%2C10101%2C10202%2C10102%2C10301%2C10401%2C10402%2C1831%2C1833%2C1621&pageName=PRINTREPORT3401&pageSize=-1&pageNum=0&S_COMPANYNO=KKDC&N_COMPANYNAME=KKMart&S_CONO=OM19039&S_COUNTRYCODE=MY&S_AUTHOWNERNOS=KK%2Cally%2Clina%2CS001&IP=192.168.199.194&N_VIEWNAME=12.1%20%E6%8A%A5%E8%A1%A8%E6%89%93%E5%8D%B0&S_OPERATIONTYPE=Export&  
RedisKey=Response%3AS_TYPE%3A1%3AS_INDTNO%3ASUPERMARKET%3AS_COMPANYNO%3AKKDC%3AD_TIMESTAMP%3A1r7o8cc1aqm&I_EXPORTTYPE=0&I_PRINTREPORTNAME=3401&N_REPORTTITLE=RW3401%E8%BF%9B%E8%B4%A7%E4%B8%8A%E6%9E%B6%E5%8D%95  
9、就是Printer.aspx，分了两步：（Printer.aspx不会查任何的后台数据）  
a、会根据传入的【报表编号】去Redis里面抓，此报表的配置Json（不是结果）  
例如：编号1234，则配置到Redis报表Json的Key：业态+仓+PRINTREPORT+1234  
b、【8】里面的【结果RedisKey】会自动填充【9-a】  
10、水晶报表模板xxx.rpt，如果需要就新增，如果不需要就用原来的默认的模板

#### 11、12.1查出来的数据，是后台给的，也就是【系统中，所有能打印的报表的基础信息】  
12、每个报表的基础信息有一个关键的栏位：Rpt-Static-S_TOKENTYPE，这个就是点【打印】时，会自动呼叫的后台Token  
13、每个报表的Rpt-Static-I_NAME唯一（不能重复）  
14、点12.1【打印】，会跳出Winform条件筛选界面  
15、12.1winform分为两区：查询容器、Detail容器，容器中的栏位supremeCode和icon，决定了不同的报表，显示的栏位  
16、每一个报表会有一个【配置Json】在Redis里面，决定了：纸型、表头、明细、页脚等诸多内容  
17、每一个报表会对应一个关键的【水晶报表的名字，xxxx.rpt】  
18、如果是【普通模式报表】，点【打印】，会先请求后面，得到结果，存在Redis，并把RedisKey返回给前端，  
前端会把这个Key+报表其他属性，打印成一个参数，并跳新的Url出来，请求水晶报表  
19、如果是【筛选模式报表】，先点【查询】得到结果，从Detail选择要打印的内容，点【打印】，这是结果是通过Url带到水晶报表

#### 20、数据源：标题和明细是放在一起的，利用【I_GROUPCOL】决定表头标题栏位数量，【I_GROUPCOL = 3】，就是前3个是标题栏位，后面全是明细  
商品编号、批号、效期、进货量、出货量、库存量、盘点量、杂发量、杂收量

---

结果RedisKey示例:ResponseXXX:yyy:ddd:3434554（这是一个Key）  
\[  
{  
S_OWNERNO:"kkdc",  
N_OWNERNAME:"kkdc仓",  
S_SPACENO:" A001001", //这个栏位编号是后台同仁定义的，  
"xxxxx:eeee:ttt":"324234"

}  
\]

报表RedisKey描述Json，就是根据上面的结果Key的，栏位编号进行的配置  
childrens:\[

{  
S_COLNO: "S_SPACENO",  
msgID:"xxxx3",  
}

{  
S_COLNO: "xxxxx:eeee:ttt",  
msgID:"xx4434",  
}  
\]