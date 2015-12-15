`/user/login`: 登入

`/user/logout`: 登出

`/user/register`: 註冊

`/user/forget-password`: 忘記密碼

`/user/reset-password`: 重設密碼

`/user/<user_id>/profile`: 取得使用者資料

`/user/<user_id>/photo`: 取得/上傳大頭貼 (GET/POST)

`/course`: 課程列表

`/course/create`: 新增課程

`/course/<course_id>/remove`: 刪除課程

`/course/<course_id>/student`: 課程學生列表

`/course/<course_id>/exam`: 考試列表

`/course/<course_id>/exam/add`: 新增考試

`/course/<course_id>/exam/<exam_id>/remove`: 刪除考試

`/course/<course_id>/exam/<exam_id>/problem`: 題目列表

`/course/<course_id>/exam/<exam_id>/problem/add`: 新增題目

`/course/<course_id>/exam/<exam_id>/problem/<problem_id>/student/<student_id>/source-code`: 取得/上傳程式碼 (GET/POST)

`/course/<course_id>/exam/<exam_id>/problem/<problem_id>/student/<student_id>/test-result`: 取得/上傳學生測試結果 (GET/POST)

`/course/<course_id>/exam/<exam_id>/problem/<problem_id>/student/<student_id>/score`: 取得/上傳該題成績 (GET/POST)

`/course/<course_id>/exam/<exam_id>/problem/<problem_id>/student/<student_id>/comment`: 取得/上傳該題評論 (GET/POST)

`/course/<course_id>/exam/<exam_id>/problem/<problem_id>/testdata`: 取得測試資料

`/course/<course_id>/exam/<exam_id>/student/<student_id>/attend`: 加入考試

`/course/<course_id>/exam/<exam_id>/student/<student_id>/snapshot`: 取得/上傳截圖 (GET/POST)

`/course/<course_id>/exam/<exam_id>/student/<student_id>/request-current-snapshot`: 立即取得目前截圖

`/course/<course_id>/exam/<exam_id>/student/<student_id>/monitor/start`: 開始監控學生

`/course/<course_id>/exam/<exam_id>/student/<student_id>/monitor/stop`: 停止監控學生

`/course/<course_id>/exam/<exam_id>/student/<student_id>/monitor/send-key-event`: 傳送被監控學生的 KeyEvent

`/course/<course_id>/exam/<exam_id>/student/<student_id>/score`: 取得/上傳該次考試成績 (GET/POST)

`/course/<course_id>/exam/<exam_id>/student/<student_id>/comment`: 取得/上傳該次考試評論 (GET/POST)

`/course/<course_id>/exam/<exam_id>/finish-scoring`: 閱卷完成，凍結成績

`/course/<course_id>/exam/<exam_id>/result`: 考試結果

`/course/<course_id>/exam/<exam_id>/pause`: 暫停考試

`/course/<course_id>/exam/<exam_id>/resume`: 繼續考試

`/course/<course_id>/exam/<exam_id>/halt`: 強制終止考試

`/course/<course_id>/exam/<exam_id>/extend`: 延長考試

`/course/<course_id>/exam/<exam_id>/chat/send-message`: 新增留言

`/course/<course_id>/exam/<exam_id>/chat/history`: 留言歷史紀錄