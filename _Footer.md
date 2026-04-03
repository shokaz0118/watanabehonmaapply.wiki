# 運用方法・便利機能
## 運用
### 1. ブランチ戦略

* main：常に動く本番コード
* develop（任意）：開発の集約
* feature/〇〇：各機能ごとに作成

例：
feature/login
feature/user-profile

流れ

1.featureブランチ作成
2.実装
3.Pull Request（PR）
4.レビュー
5.mainへマージ

### 2. Pull Requestベース開発

直接mainにpushしないのが鉄則。

PRでやること：
* 変更内容の説明を書く
* レビューする
* CI通す（後述）

メリット
* バグ防止
* お互いのコード理解が深まる

### 3. コミットルールを統一

ぐちゃぐちゃ防止に必須。

おすすめ形式：
feat: ログイン機能追加
fix: パスワードバグ修正
refactor: コード整理

ポイント
* 1コミット＝1変更
* 日本語でもOK（チームで統一）

## 便利機能
### 1. Issues（タスク管理）
GitHubのチケット機能

使い方：1機能＝1Issue PRと紐付け（#番号）

例： ログイン画面作成 #12

メリット
やることが見える
作業の重複防止

https://github.com/shokaz0118/watanabehonmaapply/issues 

### 2. Projects（簡易カンバン）
ボード形式で進捗管理。

カラム例：
To Do
In Progress
Done

https://github.com/shokaz0118/watanabehonmaapply/projects?query=is%3Aopen 

### 3. GitHub Actions（CI/CD）
自動化機能。

できること：
テスト自動実行
Lintチェック
デプロイ

例：
pushしたら自動テスト
PRでエラー検知

「壊れたコード」を防げる

https://github.com/shokaz0118/watanabehonmaapply/actions 

### 4. Code Review（レビュー機能）
PRでコメントできるやつ。

ポイント：
ロジックだけじゃなく設計も見る
「なぜその実装か」を聞く

https://github.com/shokaz0118/watanabehonmaapply/pulls 

### 5. Branch Protection（保護設定）
mainを守る設定。事故防止

おすすめ設定：
PR必須
レビュー承認必須
CI通過必須

https://github.com/shokaz0118/watanabehonmaapply/settings 


