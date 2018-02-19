### videosテーブル
 
カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
url   | varchar | -          | false | "https://www.youtube.com/watch?v=yrGxnfAV1R0"
title   | varchar | -          | false |"Audy S1"
description   | text | -          | false |"Audy S1の異次元の走りを刮目せよ。"
views   | integer | -          | false |500000
channel   | varchar | -          | false |"Audy公式チャンネル"
category_id | integer | -          | false |1

### videos_tagsテーブル
カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false |1
video_id | integer | -   | false |1
tag_id | integer | -   | false |1


### categoriesテーブル
カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false |1
name   | varchar | -          | false |"PV・CM"

### tagsテーブル
カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false |1
name   | varchar | -          | false |"Audy"

### commentsテーブル
カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false |1
video_id   | integer | -          | false |1
comment   | varchar | -          | true |"Audyハンパねえ"

***

参考資料
* https://qiita.com/te2u/items/78069eefc7f12253a3ee
* https://qiita.com/tor_2085/items/5ddde3062a4a547fb423
* データベース、文字の検索は遅く数字の検索が最適。
* id created_at update_atカラムは自動で入る(railsは)。
* （MySQLデータ型）http://mysql.akarukutanoshiku.com/category5/entry21.html
* (Rails⇆MySQL)https://www.rubylife.jp/rails/model/index4.html