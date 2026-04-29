# 《UI Tree》

# **基于UI2.0的DEFAULT分支的文件功能说明**

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0.0.0 | Danny | 2025.11.21 |
| 增加文件结构建议 | V1.0.0.1 | Danny | 2025.11.25 |
| Pool分业态建目录与文件  （2025.12.03会议后结论） | V1.0.0.2 | Danny | 2025.12.04 |

📄 AwmsUI_FF.csproj  
📄 Export.aspx  
📄 Global.asax  
📄 packages.config  
📄 Printer.aspx  
📁App_Data(存放UI端的一些基础Json档)  
📄baseInfor.json  
📄InitInfor.json  
📄pnsrules.json(呼叫Token的规则Json)  
📁App_Start(MVC的配置)  
📄BundleConfig.cs  
📄FilterConfig.cs  
📄RouteConfig.cs  
📄WebApiConfig.cs

📁Content(CSS、Images、Audio)

📁Controllers(MVC的Controller)  
📄AccountController.cs  
📄LoginInitializeController.cs  
📄LoginValidateController.cs  
📄ModuleController.cs  
📄PageConfigController.cs  
📄ValuesController.cs

📁Extensions(MVC的扩展类)  
📄JObjectExtensions.cs

📁Models(MVC的Models)  
📄BaseObject.cs  
📄Bulletin.cs  
📄DictionaryItemModel.cs  
📄JsonBasedObject.cs  
📄PrintReportColumnRule.cs  
📄PrintReportObject.cs  
📄PrintReportRequestModel.cs  
📄RedisBasedObject.cs  
📄ReportConstObject.cs  
📄ReportResult.cs  
📄VersionInfo.cs  
📁MVCService(MVC的Service)  
📄DictionaryManager.cs  
📄MociReportManager.cs

📁Print(水晶报表模板)

📁Scripts(JS文件)  
📁app(路由、过滤器、登录)  
📄app.js  
📄directive.js  
📄filters.js  
📄languages.json  
📄login.js  
📁component(元件，不能把业务逻辑放在这里)  
📄component.js  
📁common  
📁MociBetween  
📄moci-between.js  
📁MociCalendarbox  
📄moci-calendarbox.js  
📁MociChartMatrix  
📄moci-chartmatrix.js  
📁MociCheckbox  
📄moci-checkbox.js  
📁MociControlGroup  
📄moci-control-group.js  
📁MociDatatable  
📄moci-datatable.js  
📄moci-datatable_custom.js  
📁MociDetail  
📄moci-detail.js  
📁MociDropdown  
📄moci-dropdown.js  
📁MociDynamicNumbers  
📄moci-dynamic-numbers.js  
📁MociFileUpload  
📄moci-file-upload.js  
📁MociGridProvider  
📄moci-gridprovider.js  
📁MociLabelPanel  
📄moci-labelpanel.js  
📁MociMaster  
📄moci-master.js  
📁MociMasterGroup  
📄moci-master-group.js  
📁MociMoveButton  
📄moci-movebutton.js  
📁MociMultidropdown  
📄moci-multidropdown.js  
📁MociMultipopup  
📄moci-multipopup.js  
📁MociPagination  
📄moci-inner-pagination.js  
📄moci-pagination.html  
📄moci-pagination.js  
📁MociPassword  
📄moci-password.js  
📁MociPopup  
📄moci-popup.js  
📁MociTelescope  
📄moci-telescope.js  
📁MociTextBox  
📄moci-multitextbox.js  
📄moci-textbox.js  
📁MociTimeline  
📄moci-timeline.js  
📁MociToolbar  
📄moci-toolbar.js  
📁MociTree  
📄moci-tree.js  
📁MociUpDownTables  
📄moci-up-down-tables.js  
📁grid  
📁GridCalendarbox  
📄grid-calendarbox.js  
📁GridCheckbox  
📄grid-checkbox.js  
📁GridDropdown  
📄grid-dropdown.js  
📁GridFileUpload  
📄grid-file-upload.js  
📁GridHistory  
📄grid-history.js  
📁GridMultipopup  
📄grid-multipopup.js  
📁GridPopup  
📄grid-popup.js  
📁GridTextbox  
📄grid-textbox.js  
📁module(功能的控制器，不要把业务逻辑写在这里)  
📄main.js  
📁AssetModule  
📁DataSettingModule  
📁ImportModule  
📁InboundModule  
📁OutboundModule  
📁PerformanceModule  
📁ProductManagement  
📁StorageManagement  
📁PrintModule  
📁ProductModule  
📁ProfileModule  
📁ReturnModule  
📁SeedModule  
📁SpaceModule  
📁StochkModule  
📁StorageModule  
📁TransferModule  
📁services  
📄auth.js  
📄logininitialize.js  
📁Base(STD内核，不要写任何业务逻辑)  
📄actiondispatcher.js  
📄actionfactory.js  
📄appstore.js  
📄configstore.js  
📄core.js  
📄innerstore.js  
📄localeservice.js  
📄outerstore.js  
📄scode.js  
📄statedispatcher.js  
📄tempstore.js  
📁Pool(STD方法，业务逻辑写这里V1.0.0.2)  
📁BASE（多个业态某功能共用逻辑JS方法目录，供两个及以上的业态相关功能使用）  
📁XModule(模块名称)  
📄vfp_Product.js(多个业态共用的1.2业务逻辑)  
📁DEFAULT（公版专有业务逻辑JS方法目录）  
📁XModule(模块名称)  
📄vfp_Product.js(公版专有1.2业务逻辑写这里)  
📁EATOGETHER（饗賓专有业务逻辑JS方法目录）  
📁XModule(模块名称)  
📄vfp_Product.js(饗賓专有1.2业务逻辑写这里)  
📁SUPERMARKET（KK专有业务逻辑JS方法目录）  
📁XModule(模块名称)  
📄vfp_Product.js(KK专有1.2业务逻辑写这里)  
📄viewfunctionpool.js(两个以上功能共用的业务逻辑，写在这里，所有业态共用)  
📄modelfunctionpool.js(呼叫Token的方法)

📁Tools(工具类)  
📄extendoperator.js  
📄utils.js  
📁templates(模板)  
📄template.js  
📁html  
📄tpls-assetdata.winform.html  
📄tpls-canvas-viewer.winform.html  
📄tpls-confirm.winform.html  
📄tpls-fullscreen.winform.html  
📄tpls-master-detail.winform.html  
📄tpls-ng-file-upload-excel.html  
📄tpls-ng-file-upload.html  
📄tpls-outboundcheckin-check.winform.html  
📄tpls-outboundcheckin-stop.winform.html  
📄tpls-popup.winform.html  
📄tpls-returnwarehousecheck.winform.html  
📄tpls-sumpick.winform.html  
📄  
📁TplsMasterChart  
📄tpls-master-chart.js  
📄  
📁TplsMasterDetail  
📄tpls-master-detail.js  
📁TplsMasterTree  
📄tpls-master-tree.js

# UI文件管理结构建议(V1.0.0.2)

## 1、针对Pool方法进行分业态目录管理；

## 2、共用【BASE】目录，多个业态共用的方法；

## 3、公版【DEFAULT】业态目录，针对公版专用的方法；

## 4、其他【业态】目录，如：【EATOGETHER】饗賓专用的方法、【SUPERMARKET】KK专用的方法；

## 5、方法名称和参数不要包含【业态】【仓】等信息，防止在配置STD时产生歧义；

```
1、检验批号的方法
   checkBatchNo()     --OK
   checkSUPERMARKETBatchNo()   --No，内有SUPERMARKET业态
2、检验验收量的方法
  checkExamineQty(EatogetherQty, mode) --No，参数名称中含有Eatogether业态名称)
```

## 6、除非必要，不要在JS文件中，建立相同名称和参数的方法；