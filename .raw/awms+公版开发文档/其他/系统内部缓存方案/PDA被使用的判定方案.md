# PDA被使用的判定方案

| 修订内容 | 版本  | 作者  | 日期  |
| --- | --- | --- | --- |
| 初版  | V1.0 | tong | 2025.3.26 |
| 修改DataValue内容 | V1.1 | tong | 2025.3.31 |

## PDA使用中的判定说明

通过一个Redis HashKey 来判定是否登录中

HashKey的定义: PDAUsing:{仓库编号} =>在配置中心设定Parameter:UsingKeyPrefix:PDA

HashKey.DataKey：UUID

HashKey.DataValue: {员工编号}|{登入时间} =>PDA登录和登出实时更新

## 需要更新使用中的操作

- [x] APP登录=>增加
- [x] APP登出=>删除
- [x] APP解除登入=>删除