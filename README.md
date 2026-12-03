# Lマネージャー・NEXTROOM の Claude 連携

Claude から利用できる、2つのサービスのプラグインを配布しています。

| プラグイン | 用途 |
| --- | --- |
| [Lマネージャー](plugins/l-manager/) | LINE公式アカウントの運用ガイドを参照し、連携した事業者が許可したデータや操作を利用できます。 |
| [NEXTROOM（ネクストルーム）](plugins/next-room/) | 公開ガイドで使い方を調べ、本人が同意した面談やタスクなどの記録を確認できます。 |

## Claude Code で追加する

Claude Code のセッションで、以下を順に入力します。

```text
/plugin marketplace add kenji-toyoda-gif/claude-directory-plugins
/plugin install l-manager@life-and-finance-plugins
/plugin install next-room-guide@life-and-finance-plugins
```

必要なプラグインだけをインストールできます。利用者ごとの認証・アクセス範囲と、Claude のチャットや Cowork での使い方は、各プラグインの README をご確認ください。

[Lマネージャーの利用条件](plugins/l-manager/LICENSE)　[NEXTROOM の利用条件](plugins/next-room/LICENSE)
