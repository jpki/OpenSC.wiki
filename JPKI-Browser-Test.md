SSLクライアント認証を動作確認したブラウザ一覧

|確認|OS|ブラウザ|備考|
|---|---|---|---|
|✔|Windows 10|Microsoft Edge|BaseCSP+OpenSC minidriver|
|✗|Windows 10|Internet Explorer 11|なぜか接続できない。|
|✔|Windows 10|Google Chrome 56|BaseCSP+OpenSC minidriver、カードアクセスにとても時間がかかる|
|✔|Windows 10|Firefox 51|NSS|
|✗|Windows 8|Internet Explorer 11|わからん。。。|
|✔|Windows 8|Google Chrome 59|minidriver|
| |Windows 8|Firefox||
|✗|OS X Sierra|Safari 10|tokend経由|
|✔|OS X El Capitan|Safari 10|tokend経由|
|✗|OS X El Capitan|Google Chrome 56|tokend経由|
|✔|OS X Yosemite|Safari 8|tokend経由|
|✔|Ubuntu 16.04 LTS|Google Chrome 56|NSS|
|✔|Ubuntu 16.04 LTS|Firefox 51|NSS|
|✔|Debian 9|Google Chrome 56|NSS|
|✔|Debian 9|Firefox 51|NSS|
|✔|Debian 9|Firefox ESR 45|NSS|
