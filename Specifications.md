## ページ構成
- ./ トップページ
  - ./questions/page/xx: 質問一覧
    - ./questions/id: 質問詳細 (解答作成もここから)
    - ./questions/id:/edit 質問編集
    - ./questions/create 質問作成 (Login)
    - ./questions/post 質問作成・編集時にPOSTを投げる場所
  - ./answers 解答
    - ./answers/id:/edit 解答編集
    - ./answers/post 解答作成時にPOSTを投げる場所
  - ./mypage マイページ
  - ./login ログイン
  - ./signup 登録

## DB
- [users] id, name, pass(hash)
  - [questions] id, title, content, lang, code, user_id, created_at, modified_at, is_deleted
    - [answers] id, title, content, lang, code, user_id, question_id, created_at, modified_at, is_deleted

## 各ページ
### 問題一覧
作成日でソートして表示

ページ切り替え

#### API IN
json: {page: int}

#### API OUT
json: {currentuser: {...}, questions: {...}}

ページに応じた質問だけ

### 質問詳細
#### API IN
json: {question_id: int}

#### API OUT
json: {currentuser: {...}, questions[id=question_id]: {...}, answers[question_id=question_id]: {...}}

answersがない場合は空のリスト

### 質問編集
#### API IN
json: {question_id: int}

#### API OUT
json: {currentuser: {...}, questions[id=question_id]: {...}, is_answered: bool}

### 質問POSTする場所
#### API IN
json: {question: {...}}

id がnullのとき新規作成、そうでないときidの質問編集

#### API OUT
json: {currentuser: {...}, is_successful: bool, error: string}

### 解答編集
#### API IN
json: {answer_id: int}

#### API OUT
json: {currentuser: {...}, questions[id=question_id]: {...}, answers[id=answer_id]: {...}}

### 解答POSTする場所
#### API IN
json: {answers: {...}}

id がnullのとき新規作成、そうでないときidの解答編集

#### API OUT
json: {currentuser: {...}, is_successful: bool, error: string}

### マイページ
#### API IN
無

#### API OUT
json: {currentuser: {...}, questions[user_id=id]: {...}, answers[user_id=id]: {...}}

### ログイン
#### API IN
json: {name: string, pass: string}

#### API OUT
json: {currentuser: {...}, is_successful: bool, error: string}

### 登録
#### API IN
json: {name: string, pass: string}

#### API OUT
json: {currentuser: {...}, is_successful: bool, error: string}

