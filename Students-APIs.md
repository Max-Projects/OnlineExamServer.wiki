### 登入
`login(String userName, String password)`

`register(String userName, String password, Role role, String studentId, String email, int graduateYear, byte[] image)`

`forgetPassword(String userName)`

### 考試列表
`queryCourses()`

`queryExams(int courseId)`

`attendExam(int courseId, int examId)`

### 考試中
`submitSourceCode(int courseId, int examId, int problemId, String sourceCode)`

`queryHistoryMessages(int courseId, int examId)`

`sendMessage(int courseId, int examId, String message)`

`sendSnapshot(int courseId, int examId, byte[] snapshot)`

`getTestData(int courseId, int examId, int problemId)`

`sendKeyEvent(int courseId, int examId, KeyEvent keyEvent)`

### 考試結果

`queryExamResults(int courseId, int examId)`

### 個人資料
`getProfile()`

`resetPassword(String oldPassword, String newPassword)`

`getProfilePhoto()`

`resetProfilePhoto(byte[] image)`

### 登出
`logout()`