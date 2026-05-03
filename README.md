# kana-otorei

かなちゃん専用 お礼状ジェネレーター。

会食・ゴルフ・スポーツ観戦などで取引先からご招待いただいた後の **手紙形式のお礼状** を、過去の "100点お礼状" の文体を学習して一発生成するローカル Web アプリ。

## 背景

ChatGPT で生成すると「日頃の業務では〜」のような事務的・形式的な言葉選びになりやすく、かなちゃんの世界の "本物のお礼状" の温度感が出ない。
過去にかなちゃんが書いた本物のお礼状を学習データとして使い、文体・語彙・敬語の繊細さを完全再現することがコア価値。

## ステータス

要件定義中 — `REQUIREMENTS.md` 参照。

## Tech Stack(予定)

- Next.js (App Router) + TypeScript
- Tailwind CSS + shadcn/ui
- Claude API (Sonnet 4.6 想定)
- `.docx` 生成: `docx` パッケージ想定
- ローカル `samples/` フォルダに過去のお礼状(.docx)を配置 → 起動時にテキスト抽出して few-shot に流す

## ディレクトリ構成(想定)

```
kana-otorei/
├── samples/          # 過去のお礼状(.docx)を置く場所(.gitignore済)
├── src/
│   ├── app/          # Next.js pages
│   ├── components/   # React components (shadcn/ui)
│   ├── lib/          # ユーティリティ
│   └── server/       # Claude API 呼び出し・docx 生成
├── REQUIREMENTS.md   # 要件定義
└── README.md
```

## 使い方(将来)

```bash
pnpm install
pnpm dev
# → http://localhost:3000 でフォームに入力 → .docx ダウンロード
```
