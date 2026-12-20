#  材料原価管理アプリ
 
材料の値上げや終売があっても、レシピの原価への影響をすぐ確認できる、Next.js と Supabase を用いた業務支援アプリです。
 
## アプリ概要
 
レシピの原価を管理する企業向けのアプリです。次の3つの作業を、画面から一括で行えます。
 
- 材料の価格を、CSVから一括で更新する
- 材料の終売・リニューアル時に、レシピ内の材料を一括で置き換える
- 変更の前後で、レシピごとの原価の増減を一覧で比べる
 
企業ごとにデータを分け、企業の管理者が許可したスタッフだけが操作できます（レシピは企業秘密のため）。
 
### 解決したい課題
 
| 課題 | このアプリでの解決 |
|---|---|
| 材料の値上げ時に、該当の材料を探して一つずつ原価を更新する手間がかかる | CSVで材料価格を一括更新（更新前後をプレビューで確認） |
| 材料の終売・リニューアル時に、使っているレシピを探して変更する必要がある | 対象レシピを自動で抽出し、新旧材料を紐付けて一括置換 |
| 材料の変更で、レシピごとの原価がどう変わるか把握しにくい | 変更前後の原価・増減額・増減率を一覧で表示 |
| ExcelのVLOOKUPで、材料とレシピを紐付ける作業が煩雑 | 材料とレシピをデータベース上で紐付け、変更を自動で反映 |
 
## サイトイメージ
 
[ここにメインページ（材料一覧）のスクリーンショットを貼る]
 
| 材料一覧 | CSV取込（プレビュー） |
|---|---|
| [画像] | [画像] |
 
| 材料の一括置換 | 原価影響の比較 |
|---|---|
| [画像] | [画像] |
 
## サイトURL
 
[デプロイ後のメインページURLを貼る]
 
[デモ用のログイン方法（デモ用アカウントを用意する場合）をここに書く。本アプリはスタッフの招待制で、自己登録はできません。]
 
## 使用技術
 
- フロントエンド：Next.js、TypeScript
- バックエンド：Next.js（API Routes）
- データベース・認証：Supabase（PostgreSQL、Supabase Auth、行レベルセキュリティ）
- CSV解析：Papa Parse
- デプロイ：[デプロイ先を記入]
- バージョン管理：Git、GitHub
- テスト・デバッグ：[記入]
- CI/CD：[記入]
 
## 設計ドキュメント
 
[要件定義・基本設計・詳細設計の一覧_Googleスプレッドシート](ここにURLを貼る)
 
詳細設計時のワイヤーフレームとER図の画像は docs ディレクトリに格納しています。（[こちらからアクセス](./docs)）
 
- [ワイヤーフレーム](docs/ワイヤーフレーム.png)
- [ER図](docs/ER図.png)
 
### ER図
 
画像は [docs/ER図.png](docs/ER図.png) にもあります。矢印の向きは「親 → 子」です。`||--o{` は「1 対 0個以上」を表します。型は PostgreSQL の型です。
 
```mermaid
erDiagram
  companies ||--o{ users : "所属"
  companies ||--o{ user_permissions : "権限の対象企業"
  companies ||--o{ audit_logs : "記録"
  companies ||--o{ csv_import_logs : "記録"
  companies ||--o{ materials : "所有"
  companies ||--o{ recipes : "所有"
  companies ||--o{ change_logs : "記録"
  users ||--o{ user_permissions : "許可"
  users ||--o{ audit_logs : "操作"
  users ||--o{ csv_import_logs : "取込"
  users ||--o{ change_logs : "変更"
  materials ||--o{ material_price_histories : "価格履歴"
  materials ||--o{ material_replacements : "置換前・置換後（2回参照）"
  materials ||--o{ recipe_materials : "使用"
  recipes ||--o{ recipe_materials : "構成"
  recipes ||--o{ recipe_cost_snapshots : "原価の記録"
  recipes ||--o{ change_logs : "変更対象"
 
  companies {
    uuid id PK
    text name
    timestamptz created_at
  }
  users {
    uuid id PK
    uuid company_id FK
    text email
    text name
    boolean is_active
  }
  user_permissions {
    uuid id PK
    uuid user_id FK
    uuid company_id FK
    text permission_type
  }
  audit_logs {
    uuid id PK
    uuid company_id FK
    uuid user_id FK
    text action
    text target
    timestamptz created_at
  }
  csv_import_logs {
    uuid id PK
    uuid company_id FK
    uuid user_id FK
    integer row_count
    integer error_count
    timestamptz imported_at
  }
  materials {
    uuid id PK
    uuid company_id FK
    text name
    numeric unit_price
    text unit
    text supplier "空欄可"
  }
  material_price_histories {
    uuid id PK
    uuid material_id FK
    numeric old_price
    numeric new_price
    timestamptz changed_at
  }
  material_replacements {
    uuid id PK
    uuid old_material_id FK
    uuid new_material_id FK
    numeric conversion_rate
  }
  recipes {
    uuid id PK
    uuid company_id FK
    text name
  }
  recipe_materials {
    uuid id PK
    uuid recipe_id FK
    uuid material_id FK
    numeric amount
  }
  recipe_cost_snapshots {
    uuid id PK
    uuid recipe_id FK
    numeric cost
    timestamptz calculated_at
  }
  change_logs {
    uuid id PK
    uuid company_id FK
    uuid user_id FK
    uuid recipe_id FK "空欄可"
    text target
    timestamptz changed_at
  }
```
 
`recipe_materials` は「レシピ＋材料」の組み合わせを1つに限る（UNIQUE）制約を持ちます。
 
## 機能一覧
 
- ログイン機能（メールアドレス、パスワード、認証コードによる多要素認証）
- 材料の管理
  - 材料の一覧表示（検索・絞り込み）
  - 材料の新規登録、編集（単価を変えると、変更前の価格を履歴に保存）
- 材料価格の一括更新（CSV取込）
  - 取込前に、更新前後の価格とエラー行をプレビューで確認
  - 確認後に一括更新（途中で失敗した場合は、すべて元に戻す）
- レシピ内材料の一括置換
  - 指定した材料を使っているレシピを自動で抽出
  - 新旧の材料を紐付け、換算率を使って分量も直して一括置換
- 原価影響の比較表示
  - 変更前後のレシピ原価、増減額、増減率を一覧で表示（▲▼と色で区別）
  - 並び替え、絞り込み、レシピごとの材料の内訳
- 材料とレシピの紐付け
- 権限管理・セキュリティ
  - 企業ごとにデータを分離（Supabaseの行レベルセキュリティ）
  - 企業の管理者が、スタッフごとに操作の権限を許可
  - スタッフの招待・無効化（自己登録は不可）
  - 操作ログの記録と、権限のある人による閲覧
 
## テスト・修正の設計及び実施書
 
[テスト・修正の設計及び実施書_Googleスプレッドシート](ここにURLを貼る)
 
## アプリの改善案
 
[アプリの改善案_Googleスプレッドシート](ここにURLを貼る)
 
## 備考
 
[ESLintの実行結果_GitHub Actions](ここにURLを貼る)
 
- 活用した生成AIとその用途
  - [生成AIの名前]：[用途を記入]
- リファクタリングの規則
  - [チームの規則を記入]
 
