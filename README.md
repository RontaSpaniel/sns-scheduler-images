# sns-scheduler-images

`RontaSpaniel/sns-scheduler` の**画像中継用**パブリックリポジトリです。

## 役割

`sns-scheduler` の GitHub Actions ワークフローが、Instagram へ投稿する**その瞬間だけ**、
画像をランダムなファイル名でここに一時アップロードします。Meta がこの公開 raw URL から
画像を取得したあと（＝投稿成功後）、ワークフローが**即座に削除**します。

- 平常時、このリポジトリに画像は**常設されません**（この README のみ）。
- 個人専用ツールの一部です。第三者による利用は想定していません。

詳細は本体リポジトリ `RontaSpaniel/sns-scheduler` の `DESIGN.md` を参照してください。
