# 詳細設計書（Contigo プロジェクト）

## 1. ユーザーインターフェース設計

### 1-1. 概要
ユーザーインターフェースは **SPA（シングルページアプリケーション）** として実装する。
・フロントエンドフレームワーク: **React (Vite)**
・スタイリング: **Tailwind CSS / Vanilla CSS**
・コンポーネント配置: `frontend/src/pages/` 配下に各画面を配置し、共通レイアウトは `frontend/src/layouts/` に配置する。

### 1-2. 画面とファイル対応

| 画面名 | パス名（URL） | ファイル名 |
| :--- | :--- | :--- |
| ホーム画面 | `/` / `/home` | `Home.tsx` |
| ログイン画面 | `/login` | `Login.tsx` |
| 新規会員登録画面 | `/register` | `Register.tsx` |
| パスワード再設定（要求） | `/forgot-password` | `ForgotPassword.tsx` |
| パスワード再設定（実行） | `/reset-password` | `ResetPassword.tsx` |
| AIチャット画面 | `/chat` | `Chat.tsx` |
| 予約管理（クリニック） | `/appointments` | `Appointments.tsx` |
| プロフィール画面 | `/profile` | `Profile.tsx` |
| クリニック管理画面 | `/management` | `Management.tsx` |
| サイト管理画面 | `/site-admin` | `SiteAdmin.tsx` |
| プラン管理画面 | `/admin/plans` | `PlansManagement.tsx` |
| サポート画面 | `/support` | `Support.tsx` |
| サブスクリプション | `/subscription` | `Subscription.tsx` |

### 1-3. URL・APIエンドポイント一覧

| 画面名・部品名 | パス名（SPA） | APIエンドポイント | メソッド | 機能概要 |
| :--- | :--- | :--- | :--- | :--- |
| ログイン画面 | `/login` | `/api/auth/login` | POST | 認証・JWT発行 |
| 新規登録画面 | `/register` | `/api/auth/register` | POST | 会員登録 |
| AIチャット | `/chat` | `/api/ai/chat` | POST | AI相談（Gemini） |
| | | `/api/ai/history` | GET | チャット履歴取得 |
| 予約管理 | `/appointments` | `/api/management/requests` | GET/POST | 予約申請・一覧取得 |
| | | `/api/management/windows` | GET | 予約枠取得 |
| タクシー配車 | (AI経由) | `/api/taxi/requests` | POST | タクシー配車依頼 |
| サイト管理 | `/site-admin` | `/api/auth/admin/...` | GET/POST | ユーザー・管理者管理 |

---

## 2. ユーザインターフェース設計（共通部品・レイアウト）

### 2-1. 共通部品
主要な共通コンポーネントは `frontend/src/components/` 配下に配置する。

- **ヘッダ**: `Header.tsx` (ロゴ、ナビゲーション、ユーザーメニュー)
- **フッタ**: `Footer.tsx` (コピーライト、リンク)
- **ナビゲーション**: `Navbar.tsx`
- **カード**: `GlassCard.tsx` (透明感のあるモダンなデザイン)
- **トースト**: `Toast.tsx` (通知表示)

### 2-2. レイアウトパターン

- **MainLayout** (`frontend/src/layouts/MainLayout.tsx`)
  - 適用画面: ほぼ全ての画面（Home, Chat, Profile, Appointments 等）
  - 構成: Header + Main Content + Footer
- **AuthLayout** (認証系画面でスタイルが切り替わる場合に使用)

---

## 3. プログラム構造設計

### 3-1. アクセス制御の方式
**JWT (JSON Web Token)** を利用した認可を行い、ロールベースのアクセス制御を実施する。

#### 権限一覧

| ロール | 説明 |
| :--- | :--- |
| `guest` | ログインせずに一時的に利用可能なユーザー（7日間有効） |
| `user` | 一般会員。チャット、予約申請が可能。 |
| `clinic_admin` | クリニック管理者。自クリニックの予約枠管理、申請確認が可能。 |
| `manager` | 特定の運用管理者。 |
| `admin` | システム全体の管理者（サイト管理者）。全てのリソースにアクセス可能。 |

### 3-2. マイクロサービス構成
バックエンドは **Go** で実装された複数のマイクロサービスで構成される。

- **Auth Service** (Port 8001): 認証、ユーザー管理、JWT発行。
- **AI Service** (Port 8010): AIチャットロジック (Gemini API 連携)、会話履歴管理 (Redis)。
- **Management Service** (Port 8100): クリニック予約枠、申請の管理。
- **Taxi Service** (Port 8020): タクシー配車リクエストの処理（DB: Redis）。

### 3-3. データストア構成
- **PostgreSQL**: ユーザー情報、予約データ、監査ログなどの永続化。
- **Redis**: AIチャット履歴のキャッシュ（TTL設定あり）、タクシーリクエストの一時保存。

---

## 4. 入力値チェック（バリデーション規則）

### 4-1. 主要項目のチェック規則

| 項目名 | 形式 | 必須 | 制限事項 |
| :--- | :--- | :--- | :--- |
| 姓名 | 文字列 | 〇 | - |
| メールアドレス | Email形式 | 〇 | 重複不可 |
| 電話番号 | 数字/ハイフン | 〇 | - |
| パスワード | 文字列 | 〇 | 最小6文字以上 |
| チャットメッセージ | 文字列 | 〇 | 空送信不可 |

---

## 5. 特記事項（モダンUI/UX）
- **アニメーション**: `framer-motion` を使用したスムーズな遷移.
- **アイコン**: `lucide-react` を使用.
- **レスポンシブ**: Tailwind CSS によるモバイルファースト設計.
- **多言語対応**: `i18next` による日本語・英語等の切り替え.
