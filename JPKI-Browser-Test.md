SSLクライアント認証を動作確認したブラウザ一覧

|動作|OS|ブラウザ|OpenSCのバージョン|備考|
|---|---|---|---|---|
|✔|Windows 10|Microsoft Edge||BaseCSP+OpenSC minidriver|
|✗|Windows 10|Internet Explorer 11||なぜか接続できない。|
|✔|Windows 10|Google Chrome 56||BaseCSP+OpenSC minidriver、カードアクセスにとても時間がかかる|
|✔|Windows 10|Firefox 51|0.17.0-rc2|NSS|
|✗|Windows 8|Internet Explorer 11|0.17.0-rc2|わからん。。。|
|✔|Windows 8|Google Chrome 59|0.17.0-rc2|minidriver|
|✔|Windows 8|Firefox 54|0.17.0-rc2||
|△|OS X Sierra|Safari 10|0.17.0-rc2|tokend経由、リリース版では動作しないけどjpkiブランチで回避策あり|
|△|OS X Sierra|Google Chrome 59|0.17.0-rc2|tokend経由、ERR_BAD_SSL_CLIENT_AUTH_CERT、リリース版では動作しないけどjpkiブランチで回避策あり|
|✔|OS X El Capitan|Safari 10|0.17.0-rc2|tokend経由|
|△|OS X El Capitan|Google Chrome 59|0.17.0-rc2|tokend経由、ERR_BAD_SSL_CLIENT_AUTH_CERT、リリース版では動作しないけどjpkiブランチで回避策あり|
|✔|OS X Yosemite|Safari 8|0.17.0-rc2|tokend経由|
|✔|Ubuntu 16.04 LTS|Google Chrome 56||NSS|
|✔|Ubuntu 16.04 LTS|Firefox 51||NSS|
|✔|Debian 9|Google Chrome 56||NSS|
|✔|Debian 9|Firefox 54|0.17.0-rc2|NSS|
|✔|Debian 9|Firefox ESR 45||NSS|
