# APP登录、登出及最高权限

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.4.15 |
| 增加登出 | V1.1 | tong | 2025.4.16 |
| 增加授权分区 | V2.0 | tong | 2025.11.5 |
| 增加返回预设货主编号 | V2.1 | tong | 2026.2.24 |

## APP登录、登出及作业过程中获取最高权限

- TargetPNS: `AuthPNS`
- Topic：`AuthPNS_Login`
- TokenType:`0050`
- RequestData:

```json
{
   "I_SYSTEMTYPE":"系统类型:0:WMS 1:RF",
   "S_EMPLOYEENO":"员工編號",
   "I_LANG":"语系:0:繁体 1:简体 2:英语",
   "S_PASSWORD":"Base64Encode(Base64Encode({密码}) + {2位随机字母})",
   "S_IP":"RF设备标识"
}
```

- ResponseData:

```json
{
  "TOKEN": "jwtToken【员工编号|仓库编号|语系|授权货主|员工姓名|RF设备标识|授权分区|预设货主编号】",//V2.1
  "Employee": {
    "S_COMPANYID": "公司编号",
    "S_COMPANYNO": "仓库编号",
    "N_COMPANYNAME": "仓库名称",
    "S_EMPLOYEENO": "员工编号",
    "N_EMPLOYEENAME": "员工姓名",
    "S_INDTNO": "业态",
    "S_DEFAULTOWNERNO": "默认货主编号",
    "N_DEFAULTOWNERNAME": "默认货主名称",
    "S_AUTHORITYNO": "所属职权组别",
    "I_LANG": "语系",
    "S_AUTHSPACECATEGORYNOS": "授权分区编号,以逗号分隔（可空）" //V2.0
    "tree": {
      "Employee_Auth": [
        {
          "S_MODULEENGNAME": "授权模组ID",
          "N_MODULENAMEDES": "授权模组名称",
          "S_ENGNAME": "授权功能ID",
          "N_VIEWNAME": "授权功能排序码(两位数字)",
          "N_VIEWNAMEDES": "授权功能名称",
          "S_AUTHRANGE": "授权按钮范围",
          "I_SYSTEMTYPE": "系统类型",
          "B_ISADMIN": "是否最高权限:true/false"
        }
      ]
    }
  }
}
```

## APP登出

- TargetPNS: `AuthPNS`
- Topic：`AuthPNS_Login`
- TokenType:`0049`
- RequestData:**无需request资料，从WebData获取**