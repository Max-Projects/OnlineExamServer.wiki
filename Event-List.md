### UserEvent
  * StudentNewExam 新增考試 （學生已登入，老師新增考試）-- teacher to student
    
    : getNewExam() -> examId

  * UserStartExam 使用者開始考試 -- student to teacher

    : startExam() -> (examId, studentId)

  * UserFinishedExam 使用者結束考試 -- student to teacher (SUSPEND)

    : finishExam() -> userId

  * SubmitCode 交卷 -- student to teacher

    : getTestStatus() -> boolean (通過老師測資與否)

  * SystemError (系統錯誤) -- server to teacher

    : getSystemStatus()

### NotifyEvent

  * UserAddedExam 通知使用者加入考試 (考試開始，新增學生後，通知學生進入考試) -- teacher to student

    : joiningStudent() -> studentId

### MonitorEvent (monitor keystroke)

  * startMonitoring() teacher -> student

  * stopMonitoring() teacher -> student

  * getkeyEvent() student -> teacher

### IdleEvent (student does not do anything for over 5 min - default setting) (SUSPEND)

  * getStduentID() -> studentID

### ChatEvent
  * NewChatMessage 新增聊天訊息 -- client to every other user

  : getChatMessage()

### ExamEvent

  : getExamStatus()

```
   Start 開始 -- (學生已登入，考試尚未開始) server to every user
   Pause 暫停 -- teacher to student
   Halt 提早結束 -- teacher to student
   Extend 延長 -- teacher to student
      getExtendPeriod() -> int (分鐘)
   Finished 結束 -- server to every user
```
### ExamUpdateEvent (SUSPEND)
  * getUpdates 更新考試題目 -- teacher to student

  : getUpdates() -> String

### ScreenShotSetTimeOutEvent
  * setTimeout 設定截圖週期

  : getTimeout() -> integer

### ScreenShotRequestEvent
  * requestScreenShot 要求截圖