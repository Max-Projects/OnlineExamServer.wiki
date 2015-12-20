### UserEvent
  * UserNewTest 新增考試 （學生已登入，老師新增考試）-- teacher to student
  * UserStartExam 使用者開始考試 -- student to teacher 
  * UserFinishedExam 使用者結束考試 -- student to teacher
  * UserAddedExam 使用者加入考試 (考試開始，新增學生後，學生進入考試) -- teacher to student
  * SubmitCode 交卷 -- student to teacher

       : TestOK 通過老師測資與否

  * Idle 發呆中 (user idle over 5 min) -- student to teacher
  * SystemError (系統錯誤) -- server to teacher

### ChatEvent
  * NewChatMessage 新增聊天訊息 -- client to every other user

### TestEvent
  * Start 開始 -- (學生已登入，考試尚未開始) server to every user
  * Pause 暫停 -- teacher to student
  * Halt 提早結束 -- teacher to student
  * Extend 延長 -- teacher to student
  * Finish 結束 -- server to every user
  * UpdateExamContent 更新考試題目 -- teacher to student

### ScreenShot
  * setTimeout 設定截圖週期
  * requestScreenShot 要求截圖
