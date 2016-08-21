* テーブル：７つ
  * 人 drinkers
  * 店 restaurants
  * 蔵元 breweries
  * 酒 sakes
  * フェスティバル festivals ←「松江トランキーロ2016秋」と「2017春」を表現するためのテーブル
  * 酒出品 sake_menu_items
  * イベント「人が店で酒を飲んだ」  drinkings
  * イベント「人が店で酒に投票した」 votes

* 人テーブル drinkers
 * 氏名 full_name
 * トランキーロ名 tranquillo_name

* 店テーブル restaurants
 * 名前 name
 * 緯度 latitude
 * 経度 longitude

* 蔵元テーブル breweries
 * 名前 name

* 酒テーブル sakes
 * 名前 name
 * 蔵元id brewery_id

* 酒加温テーブル sake_temperatures
 * 名前 name (冷，室温，ぬる燗，上燗，とびきり燗)

* フェスティバルテーブル festivals
 * 名前 name
 * 開始時刻 start_at
 * 終了時刻 end_at

* 酒出品テーブル sake_menu_items
 * フェスティバルid festival_id
 * 店id restaurant_id
 * 酒id sake_id

* イベント「人が店で酒を飲んだ」 drinkings
 * タイムスタンプ created_at
 * フェスティバルid festival_id
 * 人id drinker_id
 * 店id restaurant_id
 * 酒id sake_id
 * 酒加温id sake_temperature_id

* イベント「人が店で酒に投票した」 votes
 * タイムスタンプ created_at
 * 「人が店で酒を飲んだ」id drinking_id
 * 点数 score (1〜5)
