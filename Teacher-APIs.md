### 登入
`login(String userName, String password)`

`register(String userName, String password, Role role, String studentId, String email, int graduateYear, byte[] image)`

`forgetPassword(String userName)`

### 課程列表
`queryCourses()`

`createCourse(String courseName, int year, int semester, List<String> studentIds)`

`removeCourse(int courseId)`

### 課程頁面 (顯示該課程所有考試)
`queryExams(int courseId)`

`createExam(int courseId, String examName, List<Problem> problems, Timestamp begin, int durationInMinutes)`

`removeExam(int courseId, int examId)`

`queryStudents(int courseId)`

### 考試中
`queryHistoryMessages(int courseId, int examId)`

`sendMessage(int courseId, int examId, String message)`

`getSnapshots(int courseId, int examId, String studentId)`

`requestCurrentSnapshot(int courseId, int examId, String studentId)`

`startMonitor(int courseId, int examId, String studentId)`

`stopMonitor(int courseId, int examId, String studentId)`

`pauseExam(int courseId, int examId)`

`resumeExam(int courseId, int examId)`

`haltExam(int courseId, int examId)`

`extendExam(int courseId, int examId, int extendMinutes)`

### 閱卷
`getSnapshots(int courseId, int examId, String studentId)`

`getSourceCode(int courseId, int examId, int problemId, String  studentId)`

`getStudentResult(int courseId, int examId, int problemId, String studentId)`

`scoreAndComment(int courseId, int examId, int problemId, String studentId, int score, String comment)`

`scoreAndComment(int courseId, int examId, String studentId, int score, String comment)`

目前考試只有一題

`finishScoring(int courseId, int examId)`

### 單次考試結果
`queryExamAllResults(int courseId, int examId)`

查詢單一考試所有學生成績

`queryStudents(int courseId)`

查詢該生歷次考試結果

### 個人資料
`getProfile()`

`resetPassword(String oldPassword, String newPassword)`

`getProfilePhoto()`

`resetProfilePhoto(byte[] image)`

### 登出
`logout()`