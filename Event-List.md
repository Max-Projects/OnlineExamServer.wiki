### UserEvent
  * UserStartExam 使用者開始考試 -- student to teacher 
  * UserFinishExam 使用者結束考試 -- student to teacher
  * SubmitCode 交卷 -- student to teacher
  * Idle 發呆中 (user idle over 5 min) -- student to teacher

### ChatEvent
  * NewChatMessage 新聊天訊息 -- client to every other user

### TestEvent
  * Start 開始 -- server to every user
  * Pause 暫停 -- teacher to student
  * Halt 提早結束 -- teacher to student
  * Extend 延長 -- teacher to student
  * Finish 結束 -- server to every user
