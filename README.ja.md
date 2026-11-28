# Next.js × Laravel Todo App

[English](README.md) | **日本語**

![スクリーンショット](docs/screenshot.png)

Next.js(TypeScript)のフロントエンドと、Laravel の REST API で作った Todo アプリです。
1つのリポジトリに `frontend/` と `backend/` を置いています。

| | 技術 |
|---|---|
| frontend | Next.js 14(App Router)/ React 18 / TypeScript / axios |
| backend | Laravel 11 / PHP 8.2 / SQLite |

## API(backend)

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/tasks` | 一覧 |
| GET | `/api/get_task/{id}` | 1件取得 |
| POST | `/api/save_task` | 作成 |
| POST | `/api/update_task/{id}` | 更新 |
| DELETE | `/api/delete_task/{id}` | 削除 |

## 起動方法

```bash
# backend(http://127.0.0.1:8000)
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve

# frontend(http://localhost:3000)
cd frontend
npm install
npm run dev
```

## 履歴について

もとは `-Frontend` / `-Backend` の別リポジトリを submodule でまとめていました。
`git subtree` で取り込んでいるため、分かれていた期間のコミット履歴もこのリポジトリに残っています。
