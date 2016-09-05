```
01_サインアップ                    /drinkers/sign_up -> POST /drinkers
01_サインアップ（以前にログインしたことある方は） -> POST /drinkers/sign_in
01_サインアップ_利用規約            /terms
11_吞む                          /restaurants/:id/sakes
11_吞む_投票                     /drinkings/new -> POST /drinkings
11_吞む_投票取り消し               DELETE /drinkings/:id
11_吞む_チェックイン                /restaurants -> POST /restaurants/:id/checkin
21_吞む_イベント終了後              /itstoolate
21_吞む_イベント終了後_優勝賞品発表  /thewinner
12_酒レベル                       /drinkings
13_イベント情報                    /festivals/:id
14_プロフィル                      /drinkers/edit -> PATCH /drinkers
14_プロフィル_利用規約              /terms
```

以上、自信満々な内容でもなくて、

- 01_サインアップは実質サインインなんじゃないか。パスコードがある時点で、すでにdrinkerが存在する設計のほうがいいような気がした（気がしただけかも）
- /termsはサインインしているかどうかでテンプレを切り替えたいと思ったけど、別の方法もあるかも
- /restaurants/:id/checkinは/checkin/restaurant_idでもいいかも

というかんじです
