### videosテーブル
* id 
* url
* title
* description
* views
* category_id
* tag_id
* channel_id
* created_at_id

### categoriesテーブル
* id
* name

### tagsテーブル
* id
* video_id
* name

### channelsテーブル
* id
* name

### commentsテーブル
* id
* video_id
* comment

### created_atテーブル
* id
* date 

***

参考資料
* https://qiita.com/te2u/items/78069eefc7f12253a3ee
* https://qiita.com/tor_2085/items/5ddde3062a4a547fb423
* データベース、文字の検索は遅く数字の検索が最適。