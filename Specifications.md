## ページ構成
- ./ トップページ
  - ./questions/page/:xx 質問一覧
    - ./questions/:id 質問詳細 (解答作成もここから)
   - ./questions/:id/edit 質問編集
    - ./questions/create 質問作成 (Login)
    - ~~./questions/post 質問作成・編集時にPOSTを投げる場所~~ いらない
  - ./answers 解答
    - ./answers/:id/edit 解答編集
    - ~~./answers/post 解答作成時にPOSTを投げる場所~~ いらない
  - ./mypage マイページ
  - ~~./login ログイン~~ Auth0を使用
  - ~~./signup 登録~~ Auth0を使用

## DB
- [users] id, name, pass(hash)
  - [questions] id, title, content, lang, code, user_id, created_at, modified_at, is_deleted
    - [answers] id, title, content, lang, code, user_id, question_id, created_at, modified_at, is_deleted

## 各ページ
### 問題一覧
作成日でソートして表示

ページ切り替え

#### API IN
- {page: int}

#### API OUT
- {questions: {...}, question_num_per_page: int, questions_sj}

ページに応じた質問だけ

### 質問詳細
#### API IN
- {question_id: int}

#### API OUT
- {question[id=question_id]: {...}, answers[question_id=question_id]: {...}}

answersがない場合は空のリスト

### 質問編集
#### API IN
- {question_id: int}

#### API OUT
- {question[id=question_id]: {...}, is_answered: bool}

### 質問POSTする場所
#### API IN
- {question: {...}}
- created_at, modified_at, is_deletedはいらない
- id がnullのとき新規作成、そうでないときidの質問編集


#### API OUT
- {is_successful: bool, error: string}

### 解答編集
#### API IN
- {answer_id: int}

#### API OUT
- {question[id=question_id]: {...}, answer[id=answer_id]: {...}}

### 解答POSTする場所
#### API IN
- {answer: {...}}
- created_at, modified_at, is_deletedはいらない
- id がnullのとき新規作成、そうでないときidの解答編集

#### API OUT
- {is_successful: bool, error: string}

### マイページ
#### API IN
- {"name": string}

#### API OUT
- {questions[user_id=id]: {...}, answers[user_id=id]: {...}}
