# Result Code

> ExternalPNS.CommonUtilities

# **10：成功 (Success)**

- 若該 ResultCode 有 Message 訊息 (If this ResultCode has a Message):
  - 則顯示彈窗訊息，若無則直接繼續流程 (Display a popup message; if none, proceed directly with the process).
- **Message 為陣列，多筆資料時顯示多次彈窗** (Message is an array; multiple entries will trigger multiple popups).

# **01：失敗 (Failure)**

- 彈窗顯示 Error 訊息 (Display the Error message in a popup).

# **02：彈確認窗 (Y / N) (Confirmation Popup)**

- 顯示「是否」彈跳視窗，訊息寫於 Error (Display a Yes/No popup with the message contained in the Error field).
- **需搭配參數 CheckFlag1 使用** (Requires the use of parameter `CheckFlag1`).
- **\==> 是 (Yes):** 需將 CheckFlag1 變更為 True 後再打一次 API (Change `CheckFlag1` to `True` and call the API again).
- **\==> 否 (No):** 則清空畫面回到打 API 前的狀態 (Clear the screen and return to the state prior to the API call).

# **03：彈確認窗 (Y / N) (Confirmation Popup)**

- 不影響流程進行 (Does not block the process flow).
- **需搭配參數 xxxxx 使用** (Requires the use of parameter `xxxxx`).
- **\==> 是 (Yes):** 將參數 xxxxx 設定為 True 供後續流程使用 (Set parameter `xxxxx` to `True` for use in subsequent processes).
- **\==> 否 (No):** 則清空畫面回到打 API 前的狀態 (Clear the screen and return to the state prior to the API call).

# **99：登入有效過期 (Login Session Expired)**

- 登出，並回到登入頁面 (Log out and return to the login page).

![](/api/files/019bfcf1-126b-7435-889e-8538501f7b90/rfapi_code.png)