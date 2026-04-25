# ideaForge — 思考の鍛冶場 (v0.1)

> 問いを入力すると、ideaForge 3型の思考プロセスが視覚的に成長し、
> 履歴が **腐葉土** として積層するWebツール。

osakenpiroの思考発芽3型を視覚化するツール。フロント4種では「僕の惑星」配下の衛星として位置づけ。

[👉 デモを開く（GitHub Pages）](https://osakenpiro.github.io/if-visualization/)

---

## ideaForge 3型

| 型 | 核概念 | ビジュアル | 発火フェーズ |
|---|---|---|---|
| **着火渓流型** 🔥 | 発散・水平成分 | 火花が渓流を流れ下る、粗い散乱 | 初期ブレスト |
| **沈没釣り上げ型** 🌊 | 深層抽出 | 海面下→浮上、暗→明 | 既存直観の言語化 |
| **横串剪定型** ✂︎ | 構造化 | 樹形図 + 切断線 | 定着・論文化前段 |

各型は入力テキストに応じて **再現性のあるseed** で異なる構図・密度を生成する。

---

## Phase 構成

### Phase 0 (本リリース) — 画像生成なし
- HTML+localStorage、単一ファイル完結
- 3型の選択UI、入力欄、履歴積層リスト
- CSS/SVGで暫定ビジュアル

### Phase 1 — Notion連携 + プロンプトテンプレ固定
- Notion **ideaForge DB** 作成、使用ログ蓄積
- Notion MCP経由で書込

### Phase 2 — gpt-image-2 API連携 (⏸ 凍結中)
- API課金環境整備後に着手
- $10プリペイド + Batch API + medium quality がデフォルト
- 詳細は `handoff-2026-04-25-if-visualization-cowork.md` 参照

### Phase 3 — 本番デプロイ + 「僕の惑星」衛星化
- Cloudflare Worker (API key隠蔽)
- tool-deployスキル準拠

---

## 思想的ポジショニング

| 軸 | 本家Flipbook | 本プロジェクト |
|---|---|---|
| 生成モード | 毎回ゼロから | 入力変化時のみ再生成 |
| 状態保持 | ステートレス | 履歴積層（腐葉土設計） |
| 操作原理 | クリック=全画面再生成 | 入力=局所更新 + 履歴追加 |
| 思想整合 | UI=Ubiquitous isolation極値 | UX=Unique Exchange層 |

本家の「PTDs極値」を借りつつ、osakenpiro固有の腐葉土設計・Boolean→Float思想に合わせて改造。

---

## データ構造

```json
{
  "schema_version": "1.0",
  "if_entries": [
    {
      "id": "if_<ts>_<rand>",
      "type": "ignition" | "sinking" | "pruning",
      "input": "問い",
      "timestamp": "2026-04-25T...",
      "visualization_meta": { "seed": 12345, "length": 32, "ts": ... },
      "notes": "",
      "linked_notion_page": null,
      "schema_version": "1.0",
      "history": [...]
    }
  ]
}
```

---

## AI進化織り込み (1, 2, 3, 4 適用)

1. データ層と描画層分離
2. 生成元API非依存
3. schema_version 明示
4. プロンプトテンプレ保存（型ごと）

---

## 関連

- 起案handoff (Phase 0-1): `handoff-2026-04-25-if-visualization-cowork.md`
- フルバッチ handoff: `handoff-2026-04-25-cowork-full-batch.md`
- フロント4種: `claude-shared/architecture/frontend-4-types.md`

---

*ideaForge v0.1 — osakenpiro / 2026-04-25*
