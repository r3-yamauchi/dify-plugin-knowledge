# Dify ナレッジベース更新プラグイン

**作者:** r3-yamauchi  
**バージョン:** 0.0.2  
**タイプ:** ツール  
**リポジトリ:** [https://github.com/r3-yamauchi/dify-plugin-knowledge](https://github.com/r3-yamauchi/dify-plugin-knowledge)

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/r3-yamauchi/dify-plugin-knowledge)

## 概要

これは、Dify のプラグイン機構上で動作するツールプラグインで 
[https://github.com/hjlarry/dify-plugin-knowledge](https://github.com/hjlarry/dify-plugin-knowledge) を fork して
既存ドキュメント名と一致する場合は内容を差し替え(UPSERT)られるようにしたものです。

fork版をマーケットプレイスへ登録するつもりがないため README.md を日本語で記述しています。

Difyのワークフロー内でナレッジベース（データセット）を即時更新するAPIを実行するために HTTPリクエスト・ノードを使う代わりに使用できます。
ドキュメント分割方式やインデックス設定を指定するパラメータを用意しています。

## 前提条件

- Dify ワークスペース（クラウド／セルフホスト問わず）でナレッジ機能が利用可能なこと  
- API URI（例: `https://api.dify.ai/v1`）とナレッジ更新権限を持つ API Secret  
- 登録先となるデータセット ID  
- プラグインランナーが依存する `dify_plugin` ランタイム（Python 3.12, `dify_plugin>=0.4.0,<0.7.0`）が利用可能であること  

## セットアップ手順

### 1. API 認証情報を取得する

Dify 管理画面で API URI と API Secret を取得します。

### 2. プロバイダー認証情報を設定する

プラグインをインポート後、プロバイダー設定画面で以下の項目を入力します。  

- `API URI`: Dify API のベース URL（例: `https://api.dify.ai/v1`）。末尾の `/` は入力後に自動で調整されます。  
- `API Secret`: ナレッジ更新権限を持つ API キー。機密情報として取り扱い、マスク表示します。

設定保存時、`/datasets` エンドポイントへ疎通確認が走り、認証エラーがある場合は保存できません。

### 3. データセット ID を確認する

ナレッジ（データセット）詳細画面で対象の ID をコピーします。  

### 4. ワークフローにツールを配置する

## ツールパラメータ

| パラメータ | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- |
| `dataset_id` | ✅ | – | 登録／更新対象のデータセット ID。 |
| `name` | ✅ | – | ドキュメント名。同名ドキュメントが存在する場合は差分更新を行います。 |
| `text` | ✅ | – | 登録したい本文テキスト。 |
| `indexing_technique` | ✅ | `high_quality` | インデックス方式。`high_quality`（高品質）または `economy`（軽量）を指定可能。 |
| `doc_form` | 任意 | – | チャンク方式。`text_model`（一般）、`hierarchical_model`（親子分割）、`qa_model`（Q&A）から選択。 |
| `doc_language` | 任意 | – | ドキュメント言語。Q&A チャンク方式利用時のみ有効。`English` / `Japanese` / `Chinese`。 |
| `process_rule` | ✅ | `{"mode": "automatic"}` | 前処理・分割ルールを JSON 文字列で指定。省略・空文字の場合は自動モード。 |

### process_rule のカスタマイズ

既定値（自動モード）:

```json
{"mode": "automatic"}
```

独自の前処理や分割を指定したい場合は `mode` を `custom` もしくは `hierarchical` に設定し、`rules` セクションを JSON で渡します。

#### 一般 / Q&A チャンク向け例 (`mode: custom`)

```json
{
  "mode": "custom",
  "rules": {
    "pre_processing_rules": [
      {"id": "remove_extra_spaces", "enabled": true},
      {"id": "remove_urls_emails", "enabled": true}
    ],
    "segmentation": {
      "separator": "\n\n",
      "max_tokens": 1024,
      "chunk_overlap": 50
    }
  }
}
```

#### 親子チャンク向け例 (`mode: hierarchical`)

```json
{
  "mode": "hierarchical",
  "rules": {
    "pre_processing_rules": [
      {"id": "remove_extra_spaces", "enabled": true},
      {"id": "remove_urls_emails", "enabled": true}
    ],
    "segmentation": {
      "separator": "\n\n",
      "max_tokens": 1024,
      "chunk_overlap": 50
    },
    "parent_mode": "full-doc"
  },
  "subchunk_segmentation": {
    "separator": "\n\n",
    "max_tokens": 1024,
    "chunk_overlap": 50
  }
}
```

`process_rule` は JSON 文字列として渡す必要があります。ワークフローで式を組む際はダブルクォーテーションのエスケープに注意してください。バリデーションでは `pre_processing_rules` の `id` と `enabled`、`segmentation` の `separator`・`max_tokens` が検証され、不正な形式はエラーになります。

## 実行時の挙動

- プラグインはまずドキュメント名で既存レコードを検索し、存在する場合は `/update-by-text` を呼び出します。存在しない場合は `/document/create-by-text` で新規作成します。  
- HTTP エラー時はレスポンス本文の `message` / `error` / `detail` を含む例外を返し、ワークフローで検知できます。  
- `indexing_technique` や `doc_form` を未指定または空文字で渡した場合は、既定値（高品質インデックス）が適用されます。  

## トラブルシューティング

- **認証エラー (401/403):** API URI・Secret を再確認し、対象ワークスペースのナレッジに書き込み権限があるか確認します。  
- **データセット未指定:** `dataset_id` が空の場合は即座にエラーとなるため、ワークフロー前段で必ず指定してください。  
- **process_rule の JSON エラー:** JSON 文字列のエスケープ漏れや、`max_tokens` の数値指定忘れが原因になりやすいです。  
- **HTTP タイムアウト:** 大量ドキュメント処理時はレスポンス遅延が発生することがあります。必要に応じてワークフローのリトライポリシーを調整してください。  

## 参考リンク

- fork元 : [https://github.com/hjlarry/dify-plugin-knowledge](https://github.com/hjlarry/dify-plugin-knowledge)  
- Dify 公式ドキュメント: https://docs.dify.ai/
