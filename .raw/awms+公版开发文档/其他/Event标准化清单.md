# Event标准化清单

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2024.11.18 |
| 盘点增加Type | V1.1 | tong | 2024.11.19 |
| 出货增加Event | V1.2 | tong | 2024.11.20 |

## Event清单

| 模组  | wmsi操作说明 | EventSource | EventCode | EventName | OperationType |
| --- | --- | --- | --- | --- | --- |
| 其他  | 其他  | PNS | 0   | None | 自定义 |
| 主档  | 职权组别建立 | AuthPNS | 1   | CreateRole | Hand |
| 主档  | 职权组别删除 | AuthPNS | 2   | DeleteRole | Hand |
| 主档  | 职权组别修改 | AuthPNS | 3   | UpdateRole | Hand |
| 主档  | 员工建立 | AuthPNS | 4   | CreateEmp | Hand |
| 主档  | 员工删除 | AuthPNS | 5   | DeleteEmp | Hand |
| 主档  | 员工修改 | AuthPNS | 6   | UpdateEmp | Modify/ChangePassword   /SyncRoleAuth/Login |
| 主档  | 货主建立 | PartyPNS | 7   | CreateOwner | Hand |
| 主档  | 货主删除 | PartyPNS | 8   | DeleteOwner | Hand |
| 主档  | 货主修改 | PartyPNS | 9   | UpdateOwner | Modify |
| 主档  | 客户建立 | PartyPNS | 10  | CreateCustomer | Hand/Erp |
| 主档  | 客户删除 | PartyPNS | 11  | DeleteCustomer | Hand/Erp |
| 主档  | 客户修改 | PartyPNS | 12  | UpdateCustomer | Modify/Erp |
| 主档  | 供应商建立 | PartyPNS | 13  | CreateSupplier | Hand/Erp |
| 主档  | 供应商删除 | PartyPNS | 14  | DeleteSupplier | Hand/Erp |
| 主档  | 供应商修改 | PartyPNS | 15  | UpdateSupplier | Modify/Erp |
| 主档  | 商品类别建立 | ProductPNS | 16  | CreateProductCategory | Hand/Erp |
| 主档  | 商品类别删除 | ProductPNS | 17  | DeleteProductCategory | Hand/Erp |
| 主档  | 商品类别修改 | ProductPNS | 18  | UpdateProductCategory | Modify/Erp |
| 主档  | 商品建立 | ProductPNS | 19  | CreateProduct | Hand/Import/Erp |
| 主档  | 商品删除 | ProductPNS | 20  | DeleteProduct | Hand/Erp |
| 主档  | 商品修改 | ProductPNS | 21  | UpdateProduct | Modify/Erp |
| 主档  | 储位分区建立 | DcPNS | 22  | CreateSpaceCategory | Hand |
| 主档  | 储位分区删除 | DcPNS | 23  | DeleteSpaceCategory | Hand |
| 主档  | 储位分区修改 | DcPNS | 24  | UpdateSpaceCategory | Modify |
| 主档  | 储位建立 | DcPNS | 25  | CreateSpace | Hand/Import |
| 主档  | 储位删除 | DcPNS | 26  | DeleteSpace | Hand |
| 主档  | 储位修改 | DcPNS | 27  | UpdateSpace | Modify/Auto |
| 进货  | 采购订单建立 | PurchaseOrderPNS | 100 | CreatePO | Hand/Import/Erp |
| 进货  | 采购订单删除 | PurchaseOrderPNS | 101 | DeletePO | Hand/Import/Erp |
| 进货  | 采购订单修改 | PurchaseOrderPNS | 102 | UpdatePO | Modify/Examine/Upload/Invoice/Close |
| 进货  | 验收  | PurchaseIBndPNS | 103 | InboundExamine | Start/RFWithPallet/RFTotalQty/ExamineByItem |
| 进货  | 验收确认 | PurchaseIBndPNS | 104 | InboundExamineConfirm | PalletConfirm/ExamineConfirm |
| 进货  | 上架  | PurchaseIBndPNS | 105 | InboundPutAway | PalletBind/AssignSpace/PutAway |
| 进货  | 验收还原 | PurchaseIBndPNS | 106 | InboundRevert | \-  |
| 出货  | 出货订单建立 | SalesOrderPNS | 200 | CreateSO | Hand/Import/Erp |
| 出货  | 出货订单删除 | SalesOrderPNS | 201 | DeleteSO | Hand/Import/Erp |
| 出货  | 出货订单修改 | SalesOrderPNS | 202 | UpdateSO | Modify/StopOut/OBndBatchCreate   /OBndBatchRevert/Pick   /Check/DOConfirm/ShipOut/AutoClose |
| 出货  | 截单  | SalesOBndPNS | 203 | CreateOBndBatch | Hand/Auto |
| 出货  | 截单还原 | SalesOBndPNS | 204 | DeleteOBndBatch | OBndBatchRevert |
| 出货  | 截单补货单移出 | SalesOBndPNS | 205 | OBndSupplementMoveOut | Start/Confirm |
| 出货  | 截单补货单移入 | SalesOBndPNS | 206 | OBndSupplementMoveIn | Start/Confirm |
| 出货  | 截单补货单确认 | SalesOBndPNS | 207 | OBndSupplementImm | Start/Confirm |
| 出货  | 截单补货单确认 | SalesOBndPNS | 208 | OBndSupplementConfirm | Confirm |
| 出货  | 按单拣货 | SalesOBndPNS | 209 | Pick | Start/Modify/ChgBox/Confirm/CallImm |
| 出货  | 容器检验 | SalesOBndPNS | 210 | ContainerCheck | Start/Check/Confirm |
| 出货  | 容器封条 | SalesOBndPNS | 211 | ContainerSeal | Seal/ReSeal |
| 出货  | 栈板换笼 | SalesOBndPNS | 212 | PalletMoveToCage | PalletMoveToCage |
| 出货  | 拣货检验 | SalesOBndPNS | 213 | PickWithCheck | Start/ItemStart/Confirm/AutoComplete/HandComplete |
| 出货  | 运输相关 | SalesOBndPNS | 214 | Transport | CreateDO/DeleteDO/ConfirmDO   /TruckPut/ShipOut |
| 出货  | 汇总拣货 | SalesOBndPNS | 215 | SumPick | Start/Modify/Confirm |
| 出货  | 播种  | SalesOBndPNS | 216 | Seed | Start/ChgBox/Confirm |
| 出货  | 出货结果转出 | SalesOBndPNS | 299 | OutBound | TransOut |
| 运输  | 配送单建立 | TMPNS | 300 | CreateDO | Hand |
| 运输  | 配送单删除 | TMPNS | 301 | DeleteDO | Hand |
| 运输  | 配送单修改 | TMPNS | 302 | UpdateDO | Modify/Confirm/DeleteShipDoc/ShipOut |
| 运输  | 托运单建立 | TMPNS | 303 | CreateShipDoc | Hand |
| 运输  | 托运单删除 | TMPNS | 304 | DeleteShipDoc | Hand |
| 运输  | 托运单修改 | TMPNS | 305 | UpdateShipDoc | Modify/Confirm/TruckPut/ShipOut |
| 运输  | 装车  | TMPNS | 306 | TruckPut | Start/ShipOut |
| 运输  | 容器出库单建立 | TMPNS | 307 | CreateAssetOutBound | Hand/Auto |
| 运输  | 容器出库单删除 | TMPNS | 308 | DeleteAssetOutBound | Hand |
| 运输  | 容器出库单修改 | TMPNS | 309 | UpdateAssetOutBound | Modify/Confirm |
| 运输  | 容器回库单建立 | TMPNS | 310 | CreateAssetReturn | Hand |
| 运输  | 容器回库单删除 | TMPNS | 311 | DeleteAssetReturn | Hand |
| 运输  | 容器回库单修改 | TMPNS | 312 | UpdateAssetReturn | Modify/Confirm |
| 运输  | 容器回库 | TMPNS | 313 | AssetReturn | AssetReturn |
| 退货  | 退货订单建立 | ReturnOrderPNS | 400 | CreateRO | Hand/Import/Erp |
| 退货  | 退货订单删除 | ReturnOrderPNS | 401 | DeleteRO | Hand/Import/Erp |
| 退货  | 退货订单修改 | ReturnOrderPNS | 402 | UpdateRO | Modify/Examine/Upload/Close |
| 退货  | 验收  | ReturnIBndPNS | 403 | ReturnExamine | Start/RFTotalQty |
| 退货  | 验收确认 | ReturnIBndPNS | 404 | ReturnExamineConfirm | ExamineConfirm |
| 退货  | 上架  | ReturnIBndPNS | 405 | ReturnPutAway | AssignSpace/PutAway |
| 退货  | 装箱  | ReturnIBndPNS | 406 | ReturnBoxPacking | OriginBox/PCS |
| 退货  | 多货箱封条 | ReturnIBndPNS | 407 | ReturnBoxSeal | Seal/ReSeal |
| 退货  | 退厂单建立 | MiscPNS | 408 | CreateReturnToSupplier | Hand/Batch |
| 退货  | 退厂单删除 | MiscPNS | 409 | DeleteReturnToSupplier | Hand |
| 退货  | 退厂单修改 | MiscPNS | 410 | UpdateReturnToSupplier | Modify/OpenBoxQC/Confirm/Complete/HandAssign/AutoAssign |
| 退货  | 退货验收还原 | ReturnIBndPNS | 411 | ReturnIBndRevert | \-  |
| 调整  | 储位调整单建立 | MiscPNS | 500 | CreateLocAdj | Hand/Auto/BoxReturn |
| 调整  | 储位调整单删除 | MiscPNS | 501 | DeleteLocAdj | Hand/Auto |
| 调整  | 储位调整单修改 | MiscPNS | 502 | UpdateLocAdj | Modify/Confirm/Complete |
| 调整  | 储位调整移出 | MiscPNS | 503 | LocAdjMoveOut | Start/Confirm |
| 调整  | 储位调整移入 | MiscPNS | 504 | LocAdjMoveIn | Start/Confirm |
| 调整  | 属性调整单建立 | MiscPNS | 505 | CreateAttAdj | Hand |
| 调整  | 属性调整单删除 | MiscPNS | 506 | DeleteAttAdj | Hand |
| 调整  | 属性调整单修改 | MiscPNS | 507 | UpdateAttAdj | Modify/Confirm/Complete |
| 调整  | 报废单建立 | MiscPNS | 508 | CreateWriteOff | Hand/Batch |
| 调整  | 报废单删除 | MiscPNS | 509 | DeleteWriteOff | Hand |
| 调整  | 报废单修改 | MiscPNS | 510 | UpdateWriteOff | Modify/Confirm/Complete |
| 调整  | 杂收单建立 | MiscPNS | 511 | CreateStockReceive | Hand/Import |
| 调整  | 杂收单删除 | MiscPNS | 512 | DeleteStockReceive | Hand |
| 调整  | 杂收单修改 | MiscPNS | 513 | UpdateStockReceive | Modify/Confirm/Complete |
| 调整  | 杂发单建立 | MiscPNS | 514 | CreateStockIssue | Hand |
| 调整  | 杂发单删除 | MiscPNS | 515 | DeleteStockIssue | Hand |
| 调整  | 杂发单修改 | MiscPNS | 516 | UpdateStockIssue | Modify/Confirm/Complete |
| 调整  | 一般补货单建立 | MiscPNS | 517 | CreateRegularSupplement | Batch |
| 调整  | 一般补货单删除 | MiscPNS | 518 | DeleteRegularSupplement | Hand |
| 调整  | 一般补货单修改 | MiscPNS | 519 | UpdateRegularSupplement | Modify/Confirm/Complete |
| 调整  | 一般补货单移出 | MiscPNS | 520 | RegularSupplementMoveOut | Start/Confirm |
| 调整  | 一般补货单移入 | MiscPNS | 521 | RegularSupplementMoveIn | Start/Confirm |
| 调整  | 配送异常建立 | MiscPNS | 522 | CreateShipmentDiff | Hand/Erp |
| 调整  | 配送异常修改 | MiscPNS | 523 | UpdateShipmentDiff | Modify/Confirm/Complete |
| 调整  | 错帐调整建立 | MiscPNS | 524 | CreateErrorAdj | Hand/Auto |
| 调整  | 错帐调整删除 | MiscPNS | 525 | DeleteErrorAdj | Hand |
| 调整  | 错帐调整修改 | MiscPNS | 526 | UpdateErrorAdj | Modify/Confirm/Complete |
| 盘点  | 盘点单建立 | StockTakingPNS | 600 | CreateStockTake | Hand |
| 盘点  | 盘点单删除 | StockTakingPNS | 601 | DeleteStockTake | Hand |
| 盘点  | 盘点单修改 | StockTakingPNS | 602 | UpdateStockTake | Start/PreSplit/Assign   /StartTaking/Taking/Confirm   /Complete/TransOut |
| 库存  | 库存异动 | InventoryAccountPNS | 700 | UpdateInventoryAccount | Auto |
| 库存  | 日结  | InventoryAccountPNS | 701 | DailyBalance | ReceiveData/Hand/Auto |
| 加工  | BOM建立 | ProcessPNS | 800 | CreateBOM | Hand/Erp |
| 加工  | BOM删除 | ProcessPNS | 801 | DeleteBOM | Hand/Erp |
| 加工  | BOM修改 | ProcessPNS | 802 | UpdateBOM | Modify |
| 加工  | 加工单建立 | ProcessPNS | 803 | CreateProcessOrder | Hand/Import/Erp |
| 加工  | 加工单删除 | ProcessPNS | 804 | DeleteProcessOrder | Hand/Import/Erp |
| 加工  | 加工单修改 | ProcessPNS | 805 | UpdateProcessOrder | Modify/Confirm/Close |
| 加工  | 加工截单 | ProcessPNS | 806 | StartProcess |     |
| 加工  | 加工拣货 | ProcessPNS | 807 | ProcessPick |     |
| 加工  | 加工验收 | ProcessPNS | 808 | ProcessExamine |     |
| 加工  | 加工截单还原 | ProcessPNS | 809 | ProcessRevert |     |