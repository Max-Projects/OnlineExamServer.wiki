每個API的傳回值均為一個型態為[Response](OnlineExamServer/OnlineExamSystemAPI/src/org/mislab/api/Response.java)的物件，檢視該Response的步驟如下：

1. 檢視API傳回值

   如執行結果失敗，系統會將[失敗原因](OnlineExamServer/OnlineExamSystemAPI/src/org/mislab/api/ErrorCode.java)儲存於code，且content中的值為**null**。

   如果執行結果為成功，code值則為**OK**，使用者可進行步驟2檢視儲存於content中的內容。

   ```
   Response r = Users.login("admin", "admin");
   if (r.success()) {
     // 系統正常執行，結果可於 r.getContent() 取得
   } else {
     // 系統發生錯誤，檢查錯誤型態
     System.out.println(r.getErrorCode());
   }
   ```

2. 檢視系統執行結果
   當系統執行成功，該API的執行結果將儲存於Response中的content，

   由於content資料型態為 `java.util.Map<String, Object>`，

   使用者需以Map存取方式取得所需內容。