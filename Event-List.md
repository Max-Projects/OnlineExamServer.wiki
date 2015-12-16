### UserEvent
  * newUserLogin 新使用者登入 -- student to teacher 
  * userLogout 使用者登出 -- student to teacher
  * submitCode 交卷 -- student to teacher
  * idle 休息中 (user idle over 5 min) -- student to teacher

### ChatEvent
  * newChatMessage 新聊天訊息 -- client to every other user

### TestEvent
  * start 開始 -- server to every user
  * pause 暫停 -- teacher to student
  * halt 提早結束 -- teacher to student
  * extend 延長 -- teacher to student
  * finish 結束 -- server to every user
