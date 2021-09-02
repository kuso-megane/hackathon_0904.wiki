## ページ構成
- ./ トップページ
  - ./questions/page/xx: 質問一覧
    - ./questions/id: 質問詳細
    - ./questions/id:/edit 質問編集
    - ./questions/create 質問作成 (Login)
    - ./questions/post 質問作成時にPOSTを投げる場所
  - ./answers 解答
    - ./answers/id:/edit 解答編集
    - ./answers/create 解答作成 (Login)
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
json: {page: xx}

#### API OUT
json: {questions: {...}}

ページに応じた質問だけ

### 質問詳細
#### API IN
json: {question_id: xx}

#### API OUT
json: {questions[id=question_id]: {...}, answers[question_id=question_id]: {...}}

answersがない場合は空のリスト

### 