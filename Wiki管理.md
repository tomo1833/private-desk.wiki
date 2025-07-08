## Wiki管理の概要
- 目的  
日常の気づきやメモを Markdown 形式で気軽に記録するための機能です。  
README の “主な機能” でも Wiki/日報 が挙げられており、一覧表示・編集・削除が行えます

- データ構造  
SQLite の wiki テーブルに以下のカラムで保存されます
```sql
CREATE TABLE wiki (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
- UI 特徴  
一覧は付箋風のカード (sticky note) で表示されます。  
新規作成・詳細表示・編集・削除は Next.js のページとしてそれぞれ `/wikis/new`, `/wikis/[id]`, `/wikis/edit/[id]` で提供されています。

## 主な操作
- 一覧取得  
`GET /api/wiki` で全件取得、`limit` クエリで最新 N 件を取得可能。

- 新規登録  
`POST /api/wiki` に `title`と `content`を送信すると登録できます。必須項目が不足すると 400 を返します。

- 更新  
`PUT /api/wiki/{id}` に `title` と `content` を送信して更新します。

- 削除  
`DELETE /api/wiki/{id}` で該当エントリを削除します。

- 検索  
`/search` ページではパスワード、Wiki、日報、ブログを横断検索でき、Wiki の内容も対象です。

## 使い方のヒント  
1. Markdown で記述  
見出しやコードブロックが利用でき、表示時に remark-gfm と rehype-highlight を通してレンダリングされます。

2. 付箋風メモとして整理  
一覧ページのカードは付箋のようなデザインで、登録日時が小さく表示されます。タイトルだけ確認したいときに便利です。

3. トップページから最近の Wiki を確認  
/ では最新 Wiki を数件表示するようになっています。  
ここから直接編集ページへ移動することも可能です。

## まとめ  
「Wiki管理」は日々のメモやナレッジを素早く残し、後から検索・編集できる個人用の知識ベース機能です。  
検索や他のモジュール（パスワード管理・ブログ等）と合わせて使うことで、Private Desk をより便利に活用できます。
