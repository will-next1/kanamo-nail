# Nail Salon Kanamo 公開データのバックアップ

本番サイトは https://kanamo-nail.willnext.workers.dev/ です。

更新日は2026年12月24日（日本時間）です。
Cloudflare公開バージョンは 65f98bd0-0ffe-48c3-a503-6cc41b54b9ae です。
直前の公開版は bb3674d0-5467-48c2-b22c-4f7110d7efa3 です。変更前のGitコミットは 4d319e7 です。

公開用ディレクトリ public の全1,207ファイルを、同じ内容でリポジトリ直下へ保存しています。

Artの写真を差し替え、Footの拡大表示が一覧の幅に制限される問題を修正しました。
変更対象は index.html、app.js、assets/gallery-art-8994-800.webp、assets/gallery-art-8994-1448.webp です。

## 確認内容

Cloudflareの配信割合は100%です。公開ファイル1,206件の内容が手元の公開版とSHA-256で一致しました。_headers の設定をHTML 10件の応答で確認し、存在しないURLの404応答も確認しました。

公開後にChromeの画面幅390pxと1,536pxで、4枚の拡大と閉じる操作、チャットの営業時間の回答を確認しました。スマートフォン実機とSafariは未確認です。

## 復元について

本番の公開先はCloudflareです。このリポジトリは公開用ファイルのバックアップとして使用します。

以前の画像等、バックアップ側にのみ存在するファイルは残しています。復元時は公開対象を確認し、READMEや旧版画像などのバックアップ専用ファイルを公開用ディレクトリへ混ぜないでください。過去の状態はGitのコミット履歴から確認できます。

既存Cloudflare設定はWorker名 kanamo-nail、静的アセット ./public、assets.not_found_handling は 404-page です。canonical URLはCloudflareを指します。404ページもCloudflare用の内容です。

カタログ生成元、作業記録、認証情報はこのバックアップに含めていません。
