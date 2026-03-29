# 祭りインフラプラットフォーム — 開発仕様書（MVP）

## 概要

祭り文化の経済インフラとなる専用アプリ（MVP段階ではWebアプリ）。
阿波踊りを起点に、将来的には日本中の祭り文化を包含する。

**一言で言うと：** 祭り版ホットペッパービューティー × ココナラ × 投げ銭アプリ

---

## ユーザー種別

| ユーザー | 説明 | 認証 |
|---------|------|------|
| ファン | イベントを探して予約する。推しをフォロー・応援する | メール or SNSログイン |
| 担い手 | 踊り手・チーム。プロフィールを公開し、出演依頼を受ける | メール認証 + プロフィール登録 |
| 依頼主（企業） | 担い手を検索し、出演を発注する | メール認証 + 企業情報登録 |
| 管理者 | イベント作成・担い手管理・マッチング管理 | 管理画面 |

---

## 5つのコア機能

### 1. イベント検索・予約（祭り版ホットペッパー）

ファンが祭りイベントを探して、チケットを購入する。

**MVP要件：**
- イベント一覧ページ（地域・日程・ジャンルでフィルタ）
- イベント詳細ページ（日時、場所、出演者、料金、写真）
- チケット予約・購入（Stripe決済）
- 予約確認メール送信
- 多言語対応（日本語・英語 最低限）

**データモデル：**

```ts
Event {
  id, title, title_en, description, description_en,
  date, start_time, end_time,
  venue_name, venue_address, latitude, longitude,
  genre (awa_odori | yosakoi | nebuta | other),
  price, capacity, tickets_sold,
  images[], performers[] -> Performer,
  status (draft | published | sold_out | completed),
  created_at, updated_at
}
```

### 2. 担い手プロフィール・ランキング

担い手の個人ページ。動画・経歴・ファン数・評価が見える。

**MVP要件：**
- 担い手プロフィールページ（名前、写真、動画、自己紹介、所属チーム）
- 出演履歴・実績一覧
- ファン数表示
- イベントごとのランキング表示（ファン数順・評価順）
- 担い手一覧ページ（検索・ソート可能）

**データモデル：**

```ts
Performer {
  id, name, name_en, bio, bio_en,
  avatar_url, cover_image_url,
  videos[], // YouTube/Instagram embed URLs
  team_name, genre,
  fan_count, total_events, average_rating,
  is_premium, // プレミアム会員かどうか
  created_at, updated_at
}
```

### 3. ファン機能（フォロー・応援）

推しの担い手をフォローし、応援できる。

**MVP要件：**
- 担い手をフォロー/アンフォロー
- フォロー中の担い手一覧（マイページ）
- イベント参加履歴
- （Phase 4で追加）投げ銭機能
- （Phase 4で追加）応援コメント

**データモデル：**

```ts
Follow {
  id, fan_id -> User, performer_id -> Performer,
  created_at
}

Attendance {
  id, fan_id -> User, event_id -> Event,
  rating (1-5), comment,
  created_at
}
```

### 4. マッチング（企業→担い手）

企業・依頼主が担い手を探して出演を発注する。

**MVP要件：**
- 担い手検索（ジャンル・地域・評価・ファン数でフィルタ）
- 出演依頼フォーム（日程、場所、予算、人数、内容）
- 依頼一覧・ステータス管理（依頼中→交渉中→成約→完了）
- 担い手側の依頼受信・承諾/辞退
- （成約時に仲介手数料が発生）

**データモデル：**

```ts
MatchRequest {
  id, client_id -> User,
  performer_id -> Performer (nullable, 指名の場合),
  title, description,
  event_date, venue, budget,
  headcount, duration_minutes,
  status (pending | negotiating | confirmed | completed | cancelled),
  final_price, // 成約額
  created_at, updated_at
}
```

### 5. 育成・入口

「祭りを始めたい」人がチームを見つけて参加できる。

**MVP要件：**
- チーム一覧ページ（地域・ジャンルで検索）
- チーム詳細ページ（活動内容、練習日程、メンバー数、参加条件）
- 参加申し込みフォーム

**データモデル：**

```ts
Team {
  id, name, name_en, description,
  genre, region, prefecture,
  practice_schedule, member_count,
  contact_method, application_url,
  images[],
  created_at, updated_at
}
```

---

## 収益モデル（アプリ側の課金ポイント）

| 収益源 | タイミング | 料率 | 実装Phase |
|--------|-----------|------|-----------|
| チケット販売手数料 | 予約成立時 | ×%（未定） | Phase 1 |
| マッチング仲介手数料 | 成約時 | ×%（未定） | Phase 2 |
| 担い手プレミアム課金 | 月額 | 月額980円〜（仮） | Phase 3 |
| 投げ銭・グッズ手数料 | 取引時 | ×%（未定） | Phase 4 |

※手数料率は市場検証後に決定。MVP段階では課金機能の骨格だけ作る。

---

## 技術スタック（想定）

- **Frontend:** Next.js (App Router) + TypeScript + Tailwind CSS
- **Backend:** Next.js API Routes or Supabase Edge Functions
- **DB:** Supabase (PostgreSQL)
- **認証:** Supabase Auth
- **決済:** Stripe
- **画像/動画:** Supabase Storage + YouTube/Instagram embed
- **多言語:** next-intl or i18next
- **デプロイ:** Vercel

---

## MVP優先順位（Phase 2時点で必要な最小構成）

### Must Have（なければ成立しない）
- [ ] イベント一覧・詳細ページ
- [ ] 担い手プロフィールページ
- [ ] チケット予約機能（Stripe）
- [ ] 日英2言語対応
- [ ] 管理画面（イベント作成・担い手管理）

### Should Have（あると検証精度が上がる）
- [ ] 担い手ランキング表示
- [ ] ファンのフォロー機能
- [ ] 出演依頼フォーム（マッチング最小版）
- [ ] イベント参加後の評価・レビュー

### Nice to Have（Phase 3以降で追加）
- [ ] 投げ銭機能
- [ ] グッズ販売
- [ ] プレミアム課金
- [ ] チーム一覧・参加申し込み（育成機能）
- [ ] プッシュ通知
- [ ] ネイティブアプリ化

---

## ページ構成（MVP）

```txt
/                    → トップページ（イベント検索 + ヒーロー）
/events              → イベント一覧
/events/[id]         → イベント詳細 + 予約
/performers          → 担い手一覧 + ランキング
/performers/[id]     → 担い手プロフィール
/matching/new        → 出演依頼フォーム（企業向け）
/dashboard           → マイページ（ファン: フォロー・参加履歴）
/dashboard/performer → マイページ（担い手: 依頼管理・実績）
/dashboard/client    → マイページ（企業: 依頼管理）
/admin               → 管理画面
```

---

## 備考

- 構想書全文は `matsuri_vision_final.docx` を参照
- インプットメモ（Markdown化）は `docs/matsuri_vision_final_input.md` を参照
- ペルソナ詳細: ファン3層（体験ハンター / カルチャーファン / ローカルファン）、企業4パターン（インバウンド事業者 / ホスピタリティ / 地元企業 / 自治体）
- 阪大連（22名）を起点にスモールスタート
- Phase 0-1はSNS + Viator/Airbnb Experienceで検証。Phase 2でこのMVPを投入

---

## 開発スタート時の最初のセットアップ（提案）

1. `matsuri-infra-platform` を新規リポジトリ化（既存LINE BOTと分離）
2. Next.js + TypeScript + Tailwind 初期化
3. Supabaseプロジェクト作成（`dev`環境）
4. Stripeテストアカウント連携
5. 最初の画面として `/events` と `/performers` をモックデータで先行実装

