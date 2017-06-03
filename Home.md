Welcome to the slackBot wiki!

##　Restifyについて
Restify は、APIサーバーに特化した Node モジュールです。

### 使い方
```
const restify = require('restify');
const server = restify.createServer();
// .envにportを定義した場合はそれを、そうでなければデフォルトで3978番ポートで待受
server.listen(process.env.port || process.env.PORT || 3978, function () {
   console.log('%s listening to %s', server.name, server.url); 
});
// Listen for messages from users -- 下記URLに対するPOSTを待つ
server.post('/api/messages', connector.listen());

```