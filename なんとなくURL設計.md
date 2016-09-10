config/routes.rbに以下の設定を記述しているので、`rails g controller`実行時に`--skip-routes`を指定すること。

```
サインアップ                    /drinkers/sign_up -> POST /drinkers
サインアップ（以前にログインしたことある方は） -> POST /drinkers/sign_in
サインアップ_利用規約            /terms
吞む                          /restaurants/:id/sakes
吞む_投票                     /drinkings/new -> POST /drinkings
吞む_投票取り消し               DELETE /drinkings/:id
吞む_チェックイン                /restaurants -> POST /restaurants/:id/checkins
吞む_イベント終了後              /itstoolate
吞む_イベント終了後_優勝賞品発表  /thewinner
酒レベル                       /drinkings
イベント情報                    /festivals/:id
プロフィル                      /drinkers/edit -> PATCH /drinker （deviseのviewをカスタマイズ）
プロフィル_利用規約              /terms
```

