# AI提示词

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.11.14 |

## 说明

以 **_Trae CN_** 为例

## 功能

### 1\. 简单Command生成和校验

:::info
你的任务是参照前后端接口文档格式Json，增加一组对应的Command和CommandHandler、CommandValidator，并按功能要求撰写代码。编写完成后，将代码添加到后端项目结构的相应目录中，同时保持命名风格一致，并且严格遵循前后端接口文档格式。Command命名优先使用给定的名称。  
以下是前后端接口文档格式Json：  
&lt;api_documentation_json&gt;

{  
"S_DOCKNO":"码头编号"  
}  
&lt;/api_documentation_json&gt;

以下是要放到的目录：  
&lt;path&gt;

Service\\Commands\\Default\\Commands_SpaceDock  
&lt;/path&gt;

以下是要使用的Command名称：  
&lt;command_name&gt;

DockUsingCommandDefault  
&lt;/command_name&gt;

以下是功能要求：  
&lt;functional_requirements&gt;

更新码头使用状态，Validator需要做基本校验和码头是否存在的校验，同时Handler里的逻辑代码实现使用Dock.SetUsing()  
&lt;/functional_requirements&gt;

在编写代码时，请遵循以下步骤：

1. 仔细分析后端项目结构，确定Command、CommandHandler和CommandValidator代码应添加的目录。
2. 依据前后端接口文档格式Json，确保代码中的数据结构和接口符合要求，同时增加对应实体，实体在Validator里赋值
3. 使用给定的Command名称创建Command类。
4. 根据功能要求编写CommandHandler和CommandValidator的代码。
5. 保持代码的命名风格与后端项目结构中的现有代码一致。
6. 确保没有编译错误
:::

### 2\. 生成Command对应的ComandFactory接口和实现

:::info
你的任务是根据已有的某个Command生成该Command对应的CommandFactory接口和实现。接口定义在ICommandFactoryDefault，实现定义在CommandFactoryDefault，需要参考CommandFactoryDefault.BuildDockModifyCommand的实现来完成。  
首先，请仔细阅读以下已有的Command：  
&lt;Command&gt;

DockUsingCommandDefault  
&lt;/Command&gt;  
在生成接口和实现时，请遵循以下要求：

1. 接口定义在ICommandFactoryDefault中，需要清晰地定义与输入Command相关的方法。
2. 实现定义在_CommandFactoryDefault中，要正确实现ICommandFactoryDefault接口中的方法。
3. 代码要符合编程语言的语法规范，结构清晰，易于理解。
4. 确保没有编译错误
:::

### 3\. Visitor和Input里增加ComandFactory调用

:::info
你需要在某个Vm的VisitorBuildCommand时，添加新的类型。具体任务要求如下：  
首先，请仔细阅读以下某个Vm的Visitor内容：  
&lt;vm_visitor&gt;  
Service.Visitors.DockVm.DockVisitor  
&lt;/vm_visitor&gt;  
新类型的TokenType为：  
&lt;token_type&gt;  
0239  
&lt;/token_type&gt;  
Place信息如下：  
&lt;place&gt;  
00041  
&lt;/place&gt;  
BuildCommand信息如下：  
&lt;BuildCommand&gt;  
BuildDockUsingCommand  
&lt;/BuildCommand&gt;  
操作步骤如下：

1. BuildCommand时增加case调用Pool.Instance.GetCommandFactory()的某个{{BuildCommand}}方法，添加TokenType为{{TokenType}}的新类型。
2. 在Service\\Configuration\\ServiceConfig\\Matrix\\InputMatrix.json里增加此Input，Place为{{Place}}，Place支持多个，以逗号隔开。
3. 确保没有编译错误
:::