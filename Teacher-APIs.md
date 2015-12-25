### 登入
* `login(String userName, String password)`
```
Response:
{
  "role": 角色 (enum Role),
  "user": 物件 (Teacher or Student)
}
```

* `register(String userName, String password, String name, Role role, String studentId, String email, int graduateYear, byte[] image)`

老師的userId與userName相同

* `forgetPassword(String userName)`

### 課程列表
* `queryCourses()`

```
Response:
{
  "courses": [
    {
      "id": 課程編號 (int),
      "courseName": 課程名稱 (String),
      "year": 學年度 (int),
      "semester": 學期 (int),
      "teacherName": 老師名稱 (String)
    }, ...
  ]
}
```

* `createCourse(String courseName, int year, int semester, List<String> studentIds)`

```
Response:
{
  "courseId": 課程編號 (int)
}
```

* `removeCourse(int courseId)`

### 課程頁面 (顯示該課程所有考試)

* `queryExams(int courseId)`

```
Response:
{
  code: OK (enum ErrorCode),
  content: {
    "exams": [
      {
        "examId": 考試編號 (int),
        "examName": 考試名稱 (String),
        "startTime": 開始時間 (Timestamp),
        "duration": 考試時長 (int)
      }, ...
    ]
  }
}
```

* `createExam(int courseId, String examName, Timestamp begin, int durationInMinutes)`

```
Response:
{
  "examId": 考試編號 (int)
}
```

* `removeExam(int courseId, int examId)`

* `createProblem(int courseId, int examId, Problem problem)`

```
Response:
{
  "problemId": 題目編號 (int)
}
```

* `queryProblems(int courseId, int examId)`

```
Response:
{
  code: OK (enum ErrorCode),
  content: {
    "exams": [
      {
        "problemId": 題目編號 (int),
        "problemName": 題目名稱 (String),
        "description": 題目敘述 (String)
      }, ...
    ]
  }
}
```

* `queryStudents(int courseId)`

```
Response:
{
  "students": [
    {
      "id": 學號 (String),
      "name": 姓名 (String),
      "graduateYear": 畢業年度 (int),
      "state": 目前狀態 (enum UserState)
      "profilePhoto": 大頭貼 (byte[])
    }, ...
  ]
}
```

### 考試中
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

* `getSnapshots(int courseId, int examId, String studentId)`

```
Response:
{
  "snapshots": [
    {
      "snapshot": 截圖 (byte[]),
      "time": 截圖時間 (Timestamp)
    }, ...
  ]
}
```

* `requestCurrentSnapshot(int courseId, int examId, String studentId)`

* `startMonitor(int courseId, int examId, String studentId)`

* `stopMonitor(int courseId, int examId, String studentId)`

* `pauseExam(int courseId, int examId)`

* `resumeExam(int courseId, int examId)`

* `haltExam(int courseId, int examId)`

* `extendExam(int courseId, int examId, int extendMinutes)`

### 閱卷
* `getSourceCode(int courseId, int examId, int problemId, String  studentId)`

```
Response:
{
  "sourceCode": 程式碼 (String),
  "fileName": 檔案名稱 (String)
}
```

* `getStudentResult(int courseId, int examId, int problemId, String studentId)`

```
Response:
{
  "result": 執行結果 (String)
}
```

* `scoreAndComment(int courseId, int examId, int problemId, String studentId, int score, String comment)`

* `scoreAndComment(int courseId, int examId, String studentId, int score, String comment)`

* `finishScoring(int courseId, int examId)`

### 單次考試結果
* `queryExamAllResults(int courseId, int examId)` 查詢單一考試所有學生成績

```
Response:
{
  "students": [
    {
      "id": 學號 (String),
      "name": 姓名 (String),
      "score": 成績 (String),
      "comment": 評語 (String)
    }, ...
  ]
}
```

* `queryStudentExamHistory(int courseId, String studentId)` 

查詢該生歷次考試結果

```
Response:
{
  "id": 學號 (String),
  "name" 姓名 (String),
  "exams": [
    {
      "examName": 考試名稱 (String),
      "startTime": 考試開始時間 (Timestamp),
      "score": 分數 (int),
      "comment" 評語 (String)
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