### 登入
* `login(String userName, String password)`

```
Response:
{
  "role": 角色 (enum Role),
  "user": 物件 (Teacher or Student)
}
```

* `register(String userName, String password, Role role, String studentId, String email, int graduateYear, byte[] image)`

* `forgetPassword(String userName)`

### 考試列表
* `queryCourses()` christine現在沒有設定課程功能

```
Response:
{
  "courses": [
    {
      "courseName": 課程名稱 (String),
      "year": 學年度 (int),
      "semester": 學期 (int),
      "teacherName": 老師名稱 (String)
    }, ...
  ]
}
```

* `queryExams(int courseId)`

```
Response:
{
  "exams": [
    {
      "examName": 考試名稱 (String),
      "examState": 考試狀態 (enum ExamState),
      "startTime": 開始時間 (Timestamp),
      "duration": 考試時長 (int)
    }, ...
  ]
}
```

* `attendExam(int courseId, int examId)`

### 考試中
* `submitSourceCode(int courseId, int examId, int problemId, String sourceCode, String sourceCodeFileName)`

* `queryHistoryMessages(int courseId, int examId)`

```
Response:
{
  "messages": [
    {
      "message": 訊息內容 (String),
      "from": 發話者名稱 (String),
      "role": 發話者角色 (enum Role),
      "time": 發話時間 (Timestamp)
    }, ...
  ]
}
```

* `sendMessage(int courseId, int examId, String message)`

* `sendSnapshot(int courseId, int examId, byte[] snapshot)`

* `getTestData(int courseId, int examId, int problemId)`

```
Response:
{
  "input": 輸入 (String),
  "output": 輸出 (String)
}
```

* `sendKeyEvent(int courseId, int examId, KeyEvent keyEvent)`

### 考試結果

* `queryExamResults(int courseId, int examId)`

```
Response:
{
  "score": 該次考試成績 (int),
  "comment": 該次考試評語 (String),
  "problems": [
    {
      "id": 題目編號 (int),
      "name": 題目名稱 (String),
      "score": 該題成績 (int),
      "comment": 該題評語 (String)
    }, ...
  ]
}
```

### 個人資料
* `getProfile()`

```
Response:
{
  "id": 學號 (String),
  "name": 姓名 (String),
  "userName": 帳號 (String),
  "email": 電子郵件地址 (String),
  "graduateYear": 畢業年度 (int)
}
```

* `resetPassword(String oldPassword, String newPassword)`

* `getProfilePhoto()`

```
Response:
{
  "profilePhoto": 大頭貼 (byte[])
}
```

* `resetProfilePhoto(byte[] image)`

### 登出
* `logout()`