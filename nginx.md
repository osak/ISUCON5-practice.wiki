# 初手
nginx.confかそれに類する場所に以下の設定を加える
```
    log_format main '[$time_local] "$request" - $status $body_bytes_sent $upstream_response_time/$request_time';
    access_log /var/log/nginx/access.log main;
```
サンプル出力：
```
[23/Aug/2016:13:24:03 +0000] "GET /diary/entry/500062 HTTP/1.1" - 200 1293 0.020/0.020
[23/Aug/2016:13:24:03 +0000] "GET /diary/entries/edwardo3657 HTTP/1.1" - 200 72884 0.137/0.137
[23/Aug/2016:13:24:03 +0000] "GET /diary/entry/500062 HTTP/1.1" - 403 466 0.015/0.015
[23/Aug/2016:13:24:04 +0000] "GET /friends HTTP/1.1" - 200 19332 0.573/0.573
[23/Aug/2016:13:24:04 +0000] "POST /friends/armand875 HTTP/1.1" - 302 0 0.009/0.009
```
TODO:
この形式のログに対して、以下のaggregationができると便利
- ステータスコード別の集計
- クエリ時間ごとの集計
- パスごとの集計
- 以上の複合