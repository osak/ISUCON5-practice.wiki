# 初手
* 以下の設定を書く
```
slow_query_log=ON
slow_query_log_file=/path/to/log/file
long_query_time=2 # クエリに2秒以上かかっているか
log_queries_not_using_indexes # インデックスを使っておらず
min_examined_row_limit=10000 # 10000行以上を走査している
```