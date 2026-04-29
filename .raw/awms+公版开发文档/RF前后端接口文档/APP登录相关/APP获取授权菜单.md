# APP获取授权菜单

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.04.15 |
| 1\. 新增 Menu 清單 | V1.1 | Stanley | 2025.04.17 |
| 1\. 新增 7.1.3 與 7.1.4 的菜單  2\. 新增菜單英文 | V1.2 | Stanley | 2025.04.21 |
| 配合RF调整返回格式 | V2.0 | tong | 2026.1.23 |
| 功能ID碼數修正 | V2.1 | kevin | 2026.1.23 |
| 最上層目錄編碼 | V2.2 | Kevin | 2026.4.22 |

---

### Menu 清單

| 模組  | 編號  | 功能名 | 功能名(英文) V1.2 | 功能ID | 備註  |
| --- | --- | --- | --- | --- | --- |
| 進貨  |     | 進貨  |     | **RFFrm_00_00_03** |     |
| 3.1 | 進貨驗收 | Inspection Operation | RFFrm_00_03_01 |     |
| 3.1.1 | 商品驗收 | Inspection with Item | RFFrm_03_01_01 |     |
| 3.1.2 | 棧板驗收 | Inspection with Pallet | RFFrm_03_01_02 |     |
| 3.2 | 進貨上架 | Putaway | RFFrm_03_02 | 無第三階，僅兩碼 |
| 出貨  |     | 出貨  |     | **RFFrm_00_00_04** |     |
| 4.2 | 揀貨作業 | Picking Operation | RFFrm_00_04_02 |     |
| 4.2.1 | 揀貨作業 | Picking (Order) | RFFrm_04_02_01 |     |
| 4.2.2 | 載具揀貨 | Container Picking | RFFrm_04_02_02 |     |
| 5.2 | 播種作業 | Seed Operation | RFFrm_05_02 |     |
| 退貨  |     | 退貨  |     | **RFFrm_00_00_06** |     |
| 6.1 | 銷退驗收 | Return Inspection | RFFrm_00_06_01 |     |
| 6.1.1 | 總量驗收 | Inspection with Total Qty | RFFrm_06_01_01 |     |
| 6.1.2 | 裝箱驗收 | Inspection with Box | RFFrm_06_01_02 |     |
| 6.2 | 退貨裝箱 | Return Boxing | RFFrm_06_02 |     |
| 6.3 | 銷退上架 | Return Putaway | RFFrm_00_06_03 |     |
| 6.3.1 | 銷退商品上架 | Item Putaway | RFFrm_06_03_01 |     |
| 6.3.2 | 退貨箱上架 | Return Box Putaway | RFFrm_06_03_02 |     |
| 調整  |     | 調整  |     | **RFFrm_00_00_07** |     |
| 7.1 | 調整作業 | Inventory Adj. | RFFrm_00_07_01 |     |
| 7.1.1 | 調出作業 | Order Inventory Adj. Out | RFFrm_07_01_01 |     |
| 7.1.2 | 調入作業 | Order Inventory Adj. In | RFFrm_07_01_02 |     |
| 7.1.3 | 即時儲位調整 | Non-Order Location Adj. | RFFrm_07_01_03 | V1.2 |
| 7.1.4 | 即時移出移入 | Non-Order Adj. | RFFrm_07_01_04 | V1.2 |
| 盤點  |     | 盤點  |     | **RFFrm_00_00_09** |     |
| 9.1 | 盤點作業 | Inventory Result Input | RFFrm_00_09_01 |     |
| 9.1.1 | 盤點作業 | Inventory Result | RFFrm_09_01_01 |     |
| 9.1.2 | 立庫作業 | AS/RS Invetory Result | RFFrm_09_01_02 |     |
| 庫存  |     | 庫存  |     | **RFFrm_00_00_10** |     |
| 10.1 | 庫存查詢 | Inventory | RFFrm_00_10_01 |     |
| 10.1.1 | 商品庫存查詢 | Item Inventory | RFFrm_10_01_01 |     |
| 10.1.2 | 儲位庫存查詢 | Location Inventory | RFFrm_10_01_02 |     |

---

## 获取授权菜单

- TargetPNS: `AuthPNS`
- Topic：`AuthPNS_Query`
- TokenType:`0058`
- Memo:`RF菜单限制最多三级`
- RequestData:**无需request资料，根据WebData的S_EMPLOYEENO返回**
- ResponseData:

```json
{
    "ResultCode": "固定给10",
    "Menu1List": [ 
        {
            "FormNum1st": "顶层授权模组ID",
            "FormName1st": "顶层授权模组名称",
            "Button1st": "顶层授权模组ID的最后一位",
            "Menu2List": [
                {
                    "FormNum2nd": "子授权模组ID",
                    "FormName2nd": "子授权模组名称",
                    "Button2nd": "子授权模组ID的最后一位",
                    "Menu3List": [
                        {
                            "FormNum3nd": "授权功能ID",
                            "FormName3nd": "授权功能名称",
                            "Button3nd": "授权功能ID的最后一位"
                        }
                    ]
                },
                {
                    "FormNum2nd": "授权功能ID",
                    "FormName2nd": "授权功能名称",
                    "Button2nd": "授权功能ID的最后一位"
                }
            ]
        }
    ]
}
```

- Sample:

```
{
    "ResultCode": "10",
    "Menu1List": [
        {
            "FormNum1st": "RFFrm_00_03",
            "FormName1st": "進貨",
            "Button1st": "3",
            "Menu2List": [
                {
                    "FormNum2nd": "RFFrm_03_01",
                    "FormName2nd": "進貨驗收",
                    "Button2nd": "1",
                    "Menu3List": [
                        {
                            "FormNum3nd": "RFFrm_03_01_01",
                            "FormName3nd": "單筆驗收",
                            "Button3nd": "1"
                        }
                    ]
                },
                {
                    "FormNum2nd": "RFFrm_03_02",
                    "FormName2nd": "商品入庫上架",
                    "Button2nd": "2"
                }
            ]
        },
        {
            "FormNum1st": "RFFrm_00_04",
            "FormName1st": "出貨",
            "Button1st": "4",
            "Menu2List": [
                {
                    "FormNum2nd": "RFFrm_04_01",
                    "FormName2nd": "彙總揀貨作業",
                    "Button2nd": "1"
                },
                {
                    "FormNum2nd": "RFFrm_04_04",
                    "FormName2nd": "出貨輸入",
                    "Button2nd": "4"
                }
            ]
        }
    ]
}
```