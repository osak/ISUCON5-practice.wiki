### 概論
* [ISUCON予選突破を支えたオペレーション技術（ゆううきブログ）](http://blog.yuuk.io/entry/web-operations-isucon)
 * デプロイ自動化はするべき
    * 雑なシェルスクリプトでよい
    * Slackへ開始・終了通知
 * リソース利用率の把握
    * 外形監視（アプリの死活判定）https://mackerel.io/ja/docs/entry/external-monitoring
    * MySQLのデータサイズ
    * アクセスログ解析（アクセスパターンやレスポンスタイム測定のため）
       * LTSV使うとよい？
    * MySQLのSlow Queryログ
       * 最後にオフにするのを忘れずに！
       * ログのオンオフも監視しとくとよさそう？
    * ログローテーション（デプロイをトリガにする？）
 * 全員の認識を合わせる
    * どんなアプリ？
    * どんなテーブルがある？
    * どんなコード？
 * 競技終了前のチェックポイント
    * [ ] ディスクの容量に空きはあるか？
    * [ ] ページは正常に表示されてるか？
    * [ ] ログの出力を切る
    * [ ] OSごと再起動しても大丈夫か？
    * このへん自動化できそう
 * OS・ミドルウェアのチューニングで劇的に点が伸びることはあまりない
   * リソース消費が減るので点が減りにくくはなる
 * Opsはシステムを俯瞰して作戦を決める
 * 使う可能性高いので、redisとかmemcachedはとりあえず入れとくといいのでは
 * 予選では全部1台のサーバでやるので、unix socketを使うと速くてよい
* [ISUCON4 予選でアプリケーションを変更せずに予選通過ラインを突破するの術](http://kazeburo.hatenablog.com/entry/2014/10/14/170129)
* [ISUCONの勝ち方](http://www.slideshare.net/kazeburo/isucon-yapcasia-tokyo-2015)
  * プロファイリング重要
    * アプリのプロファイル
      * strace （まじで？）
      * tcpdump
    * サーバの負荷
      * top, iftop, iotop
    * サーバ構成の把握
      * 設定がtypoしてたり罠があったりするよ！
  * コンテキストスイッチを減らす
    * H2Oはプロセスではなくスレッドベースで並列処理するため速い

### ISUCON5 予選
* [予選通過チームリストとそのwriteup](https://docs.google.com/a/indeed.com/spreadsheets/d/1WPpb3dqEtOuCCK6sUGv-do7eYtDc8SZ1123DMk3m52M/edit?usp=sharing)