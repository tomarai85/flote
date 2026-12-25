<p align="center"><a href="./README.md">English</a> &nbsp;|&nbsp; <strong>日本語</strong></p>

# Leftline（旧 Flote）

走り書きをチェックリストに整え、中断のあとに「書いていた一行」を示す、Mac の浮かぶ付箋です。

**[Leftline をダウンロード（無料・Mac 用）](https://github.com/tomarai85/leftline/releases/latest/download/Leftline.dmg)** · Apple Silicon 搭載の Mac · macOS 14 以降 · アカウント不要 · Apple の公証済み

![「整える」の前と後。6 行の走り書きが、見出し、要点 2 つ、チェックリスト 3 つになっている](./docs/organize.png)

- **書く**: Option+Space で、どのアプリの上にも付箋が出ます。全画面のアプリの上にも出ます。
- **整える**: 1 回押すと、書いたものが見出し・要点・チェックリストになります。もう 1 回押すと元の文章に戻ります。
- **続きから始める**: 中断するときに付箋をしまうと、あとで書いていた一行を画面の端に示します。クリックすると、その行から書けます。

![画面の端に出る小さなカード。次に書く一行を示している](./docs/resume.png)

## 試す

1. [Leftline.dmg をダウンロード](https://github.com/tomarai85/leftline/releases/latest/download/Leftline.dmg)して開き、Leftline を「アプリケーション」にドラッグします。
2. Leftline を起動し、「はじめる」を押します。
3. 開いた付箋に何行か書き、「整える」（杖のボタン）を押します。
4. `Option + Space` を押して一行書き、付箋の「…」メニューから「しまって、続きを知らせる」を選んで、作業に戻ります。

しまった付箋は、画面のガラスのしおりを押すと一覧から開けます。一覧には付箋ごとに残りの用事が並び、そこで済みにできます。iPhone で見たいときは、付箋の「…」メニューから Apple のリマインダーに写せます。更新は、メニューバーの Leftline アイコンから「アップデートを確認…」を選びます。[最新版の変更点](https://github.com/tomarai85/leftline/releases/latest)

## AI とメモの扱い

メモは Mac の中に AES-256-GCM で暗号化して保存します。利用状況の収集はしていません。

「整える」は、対応する Mac なら AI のモデルがなくても使えます。モデルがあると、用事とそれ以外の行をより正しく見分けます。使えるのは、Apple Intelligence（macOS 26 以降の対応機種）か、一度だけダウンロードするローカルモデル（880 MB）です。どちらも Mac の中で動きます。設定で Claude のキーや OpenAI 互換のサービスを追加することもできます。その場合は、整理する付箋の本文がその送り先へ送られることがあります。

削除したメモは 30 日間、元に戻せます。

## ソースからビルドする

```
cd apps/macos
open Flote.xcodeproj
```

`Cmd + R` で起動します。ここにあるソースは 1.0.5 のもので、配布中の版より古いものです。

---

## License -- FSL-1.1-ALv2

Leftline は **Source-available** で公開している:

- **今すぐ可能** (= Permitted Purpose):
  - 個人利用 (= 自分の Mac で end user として使う)
  - 内部利用 (= あなたの会社 / 研究室 内で employee や contractor に配って使う)
  - 非商用の教育 / 研究
  - source code を読む / 改造する / 自分の fork を作る
- **禁止** (= Competing Use):
  - Leftline を SaaS / 商用 product としてホスティングし、 第三者に提供する
  - Leftline と同等機能を提供する商用 product を作る
- **2 年後** (= 2028-05-27 以降): 自動的に **Apache License 2.0** に切り替わる (= [Functional Source License](https://fsl.software/) の future grant clause)

詳細は [LICENSE.md](./LICENSE.md) を参照。 「FSL-1.1-ALv2」 = 「FSL-1.1-Apache-2.0」 と同義 (= ALv2 = Apache License Version 2.0)。

### なぜ FSL を選んだか

- **MIT / Apache 即時公開**: 「同じものを別 brand で売る」 fork を防げない
- **AGPL**: コミュニティに「使いにくい」 印象 (= 派生 product 全 source 公開強制)
- **完全クローズド**: 個人開発の透明性 / 信用が出せない
- **FSL** はこの 3 つの中間。 2 年の保護期間後に自動 OSS 化することで、 「個人開発の速度 + 真似され防止 + 長期 community 還元」 を同時に取る

---

## Roadmap

### Phase 1 (= 2026-05、 本リポジトリの公開 -- 2026-07 時点で v1.0.5 まで到達)
- GitHub source-available 化 (= FSL-1.1-ALv2)
- LP に GitHub link + 無料 beta narrative + 事前 email waitlist 追加
- 無料 beta 継続 (= 当面 0 円、 期間制限なし)
- Apple Developer Program 加入 + 正式署名 + Notarization 完了 (= v1.0 以降)、 GitHub Releases 経由の 公証済み dmg 配布 + Sparkle 自動更新
- AI Organize を Apple Foundation Models (macOS 26+) + 内蔵ローカルモデル (Qwen 2.5 MLX) のオンデバイス構成に刷新、 Ollama 依存を撤廃。 Claude に加え Gemini の BYO API key にも対応

### Phase 2 (= 時期未定、 freemium-light 検討)
- 認知拡大 (= GitHub star / DAU / AI 検索 hit のいずれか) 確認後に 新規 user 対象で ¥300 級 paid 化を検討
- 既存無料 user の grandfather 設計は Phase 2 で別決定
- pricing 決定タイミングは「AI 検索で Leftline が hit する程度になった頃」 を 1 つの目安に置いている
- waitlist email 実配信 (= Loops / ConvertKit / Buttondown 等で検討)
- Flutter Windows 版 配布

### Phase 3 以降
- 設定同期 (= Mac 複数台 / Mac+Windows)
- iOS 版検討 (= Helix iOS の delivery path 共有後)

---

## Contributing

Phase 1 期間中は **Issue 受付のみ**:

- バグ報告 / 機能要望 / 使い勝手 feedback → GitHub Issues に大歓迎
- Pull Request → **当面 close 運用**。 個人開発の速度を維持するため、 2 年後の OSS 化 (= Apache 2.0 自動移行) timing で PR 受付を再開する予定

理由:
- Phase 1 は brand voice / 設計思想を locked-in する段階
- 個人開発者 1 人で merge / review する code review 帯域がない
- 2 年経って Apache 2.0 化した時点で fork + 改造 + community 主導 を始められる構造

緊急の security 報告は Issue ではなく direct contact 推奨。

---

## Acknowledgements

- **Leftline is a Direct product.** Direct は 荒井 知憲 (Tomonori Arai) が個人開発で運営する Mac native tool portfolio。 兄弟 product: [Helix](https://direct-homepage.vercel.app) (= privacy-first Chromium fork browser)。
- 走り書きを構造化する AI 処理は 既定でオンデバイス (= Apple の Foundation Models framework、 非対応 Mac では内蔵ローカルモデル Qwen 2.5 / MLX)。 任意で [Claude](https://www.anthropic.com/claude) (Anthropic) / Gemini (Google) の API key を追加すればクラウドでも処理可能
- アップデート配信は [Sparkle](https://sparkle-project.org) framework

---

## Links

- LP: https://leftline.vercel.app
- Direct (= parent): https://direct-homepage.vercel.app
- Author: Tomonori Arai (= 荒井 知憲) -- @TomArai85 on X (= 個人 brand)
- License: [FSL-1.1-ALv2](./LICENSE.md)
- この README は英語版と対等に維持しています: [English](./README.md)
