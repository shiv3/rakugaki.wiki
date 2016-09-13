# ISUCONの勝ち方

## [ISUCONの勝ち方](http://yapcasia.org/2015/talk/show/86ebd212-fab3-11e4-8f5a-8ab37d574c3a)  mercari

- [youtube](https://www.youtube.com/watch?v=vl1mYTq1ZYI)
- [slide](http://www.slideshare.net/kazeburo/isucon-yapcasia-tokyo-2015?ref=http://yapcasia.org/2015/talk/show/86ebd212-fab3-11e4-8f5a-8ab37d574c3a)

### この発表の狙い
- ISUCONに興味を持ってもらい、参加者を増やす
- 予選突破、良い成績を残すためのヒント
- Webアプリケーションのパフォーマンスに関する知識の共有と自分を含むエンジニアと業界の技術力向上

- ISUCONの順位
	- ベンチマークツールの計測したスコアにより順位が決定
	- ベンチマークがエラーとなれば失格

# ISUCONとは
via [ISUCONの勝ち方](http://yapcasia.org/2015/talk/show/86ebd212-fab3-11e4-8f5a-8ab37d574c3a)

- Webアプリケーションの高速化コンテスト
- １日かけてお題となるWebアプリケーションのチューニングをする
- アプリケーションのコードをいじることが出来ないチューニングコンテストへのアンチテーゼ

- 課題となるWebアプリケーションに対してレギュレーション範囲内であれば、どんなチューニングをしてもよい
- 職種、言語や開発・運用しているサービスの規模を超えて如何にパフォーマンスの高いWebアプリケーションを作ることが出来るか
- （開催者がそれを見て楽しむ）
- ISUCONでえられた知見が公開されることで自分を含むエンジニアと業界の技術力向上に寄与


# ISUCON

- 出題 livedoor

## 内容 問題

Blogコメント欄

# ISUCON2

- 出題 NHN Japan(livedoor)

## 内容

チケット販売サイト

# ISUCON3 予選

- 出題 面白法人カヤック

## 内容

nopaste

# ISUCON3 本戦

- 出題 面白法人カヤック

## 内容

画像投稿＋TL

# ISUCON4 予選

- 出題クックパッド

## 内容

パスワードリスト攻撃

# ISUCON4 本戦

- 出題クックパッド

## 内容

動画広告


## ISUCONから生まれた技術
- ISUCONのために生まれたWAF
	- Kossy

- より高いパフォーマンスを実現
	- Gazelle
	- Redis::Jet
	- Plack::Middleware::Session::Simple

## パフォーマンスの重要性

パフォーマンスの重要性
- UX
	-  Jakob Nielsen - Response Times: The 3 Important Limits “1.0 second is about the limit for the user's flow of thought to stay uninterrupted”
- KPI
	- Google: Using site speed in web search ranking
	- Aberdeen Group: study showed that a one second delay in page load time equals 11% fewer page views, a 16% decrease in customer satisfaction, and 7% loss in conversions.
	> http://www.nngroup.com/articles/response-times-3-important-limits/ http://googlewebmastercentral.blogspot.jp/2010/04/using-site-speed-in-web-search-ranking.html http://www.aberdeen.com/research/5136/ra-performance-web-application/content.aspx


- インフラコスト
	- 30％負荷を削減出来ると
		- c4.2xlarge 30台だと
		$9843 => $6890
		- c4.2xlarge 100台だと
		$32,810 => $22,967
	- 管理コストや障害対応のコストも減らせる
	大規模なインフラでは嬉しい


# ISUCONの勝ち方

### チーム編成
- 時間が限られているので、効率よく作業を分担し、お互いの作業をチェックし、ミスを減らすことが重要
- コミュニケーションコストを減らすため、普段から一緒に業務を行っているメンバーでチームを作ったほうが有利（お互い何が出来るか知っておいたほうが良い）
- コミュニケーション
	- 会話を重視する
		- 問題をいち早く相談して解決する
	- 目の前にいることがオススメ（無理ならばチャットなど
	- 決まった事はメモとして書き出す。
	- 後戻りを減らす。（あれどうだったっけなど、後戻りする時間がもったいない）
	- 時間配分
		- チームで認識を合わせる
			- 11:00 ~ 18:00の7時間,意外と短い
			- 最初の一時間は「まだ慌てる時間じゃない」
			- 課題の理解、プロファイリングとチューニングの方向性を決めることにだけ使う
			- 最後の30分は再起動テストに残す（ベンチマークを取る前にサーバを再起動してエラーが出ないか確認する）→出来た場合はまだ挑戦しても良いしもう終わりにしても良い
			- 実質競技をするのは５時間半程度
### 事前準備
- Private Git　Repository（他のチームに見えても良いならPublicでも良い）
- Wiki
	- メンバーのSSH公開鍵（コピペで出来るようにしたり
	- 秘伝のタレを集める（myconfなどを集めておく
- Chat room（なにかしらの記録を残しておくため slack/ircなど
- 技術選択についての簡単な打ち合わせ
- 過去問を解く(vagrantは負荷が高いのでEC2などで試すのもオススメ)
	- [ ISUCON予選突破の~~(Vagrant+Ansible)](http://d.hatena.ne.jp/tmatsuu/20150815/1439643715)


### チューニングの進め方

> 本戦ではコーヒーとか出る

#### 課題の理解
- レギュレーションや当日の説明をよく読む
	- スコアの算出方法、***失格条件は特に重要***
	- いくつまでエラーとなっても良いかなどもチェック（１つでもダメなど
	- 学生向けの夏期講習の[資料](http://isucon.net/archives/39768356.html)を読む
- ブラウザで課題となるサイトへアクセスする。
- とりあえずベンチマークを動かす(最初の３時間くらい何もしないチームがわりとある)
	- ハズレインスタンスなど、ちゃんと動いてることを確認する

#### プロファイリング
- Webアプリケーションで起きていることを知る
	- アクセスログ解析

		- ベンチマークツールがアクセスしている先を知る
			- 頻度とレスポンス時間をバランスよく見る
			- 重たいところをチューニングすれば良いという話ではない（重たいところが実はスコアとは関係なかった場合もある）
			- スコアの出方とアクセス頻度とURLがレスポンスする時間のバランスを見るのが重要
		- ツール（ほぼISUCONのために作られた
			- [nalyze_apache_logs](https://github.com/tagomoris/Apache-Log-Parser)
			- [kataribe](https://github.com/matsuu/kataribe/)

```
# vim httpd.conf
LogFormat "%h %l %u %t "%r" %>s %b "%{Referer}i" "% {User-Agent}i" "%v" "%{cookie}n" %D" combined
#わかりづらくなるので一回消してしまう（本番環境ではコワイ
$ rm /var/log/httpd/access_log
$ service httpd restart
# ベンチマーク実行
$ cat access_log | analyze_apache_logs
```

```
# cat /var/log/nginx/access.log | kataribe
```
![](https://image.slidesharecdn.com/yapc2015isucon-150824083745-lva1-app6892/95/isucon-yapcasia-tokyo-2015-48-638.jpg?cb=1440405484)

Sort By TotalのCount 1は一回しかアクセスしていないのであまり意味が無い
２番目、３番目が主にチューニング対象だということがわかる


- MySQLのSlowLog解析
	- SlowLogは通常遅いクエリしか出ない（本当に負荷がかかっているクエリではなく、早いが実行回数がすごいクエリの方が悪い場合がある）
	- クエリ実行回数と頻度の両方を見る
	- ツール
		- [pt-query-digest](https://www.percona.com/doc/percona-toolkit/2.2/pt-query-digest.html)
```
# mysqlのコンソールにて
> set global slow_query_log = 1;
> set global long_query_time = 0;
> set global slow_query_log_file = "/tmp/slow.log";
# ベンチマーク実行
$ pt-query-digest /tmp/slow.log > /tmp/digest.txt
$ rm /tmp/slow.log
# SlowLogの設定を残したままだとmysqlの実行に影響する
# 戻すときは $ service mysqld restart がラク
```

- アプリケーションのプロファイリング
	- 各プロファイリング言語のツールを使う
		- 重たいところが全体的に影響があるのかなどは考えるところではあるのでISUCONではあまり使わない
	- サーバで動いているプロセス（unicornなど）がどこと通信して、どれくらいかかっているのかを確認する
	- strace
		- システムコールレベルでアプリケーションの動作を確認
		- sqlを投げて通信を切って、また繋げて…などしていないか確認する
		- http://blog.livedoor.jp/sonots/archives/18193659.html
	- tcpdump
		- 通信内容のキャプチャ
		- 通信がわりと重たいところ

- サーバの負荷の確認
	- top 全体の確認
	- iftop　ネットワークがボトルネックの場合
	- iotop - disk io　diskはそんなに（巨大データは使わないのでメモリに乗る
	- dstat
	- など、使い慣れたものを使う

- プロファイリングの結果を読み解く慣れも必要

#### サーバ構成の把握

![](http://image.slidesharecdn.com/yapc2015isucon-150824083745-lva1-app6892/95/isucon-yapcasia-tokyo-2015-54-638.jpg?cb=1440405484)

- それぞれ、どのようなサーバ、ミドルウェアが動作しているか
- サーバ、ミドルウェアの設定
- 過去には設定のtypoや罠も
	- memcachedと思ったらmysqlのmemcachedプラグインだった/memcachedも動いていた（isucon3)


#### チューニングの方向性を決める

- サーバのおかわりはない。与えられたサーバを効率よく使い切る
- 効率のいいCPUの使い方を知る
	- [CPUの気持ちになれるツール](http://yuroyoro.hatenablog.com/entry/2014/10/20/102416)
	- コンテキストスイッチング
		- ISUCONのCPUのコア数は少ない（２コアとか
		- process/taskの切替時にCPUの状態を保存、復元
		- プロセス数が多すぎると、コンテキストスイッチの回数が増え、その処理にCPUがとられる
		![](http://image.slidesharecdn.com/yapc2015isucon-150824083745-lva1-app6892/95/isucon-yapcasia-tokyo-2015-60-638.jpg?cb=1440405484)![](http://image.slidesharecdn.com/yapc2015isucon-150824083745-lva1-app6892/95/isucon-yapcasia-tokyo-2015-61-638.jpg?cb=1440405484)

- チューニングすべき対象
	- 大量のデータの参照
	- 多サーバとの通信
		- 特にラウンドトリップのコストが大きい新規の通信開始
	- 大量のプロセス/スレッドの調節（コンテキストスイッチングを減らす）

- 目指すアプリケーション
	- 何もしないアプリケーションに如何に近づけていくか
		- 参照を減らす/しない
		- 通信を減らす/しない
		- プロセス・スレッドを減らす/使わない

#### チューニングのヒント

- Webサーバの選択
	- ![](http://image.slidesharecdn.com/yapc2015isucon-150824083745-lva1-app6892/95/isucon-yapcasia-tokyo-2015-67-638.jpg?cb=1440405484)
	限られた環境（ISUCON）ではNginx(非同期通信)が有利

	- ![](http://image.slidesharecdn.com/yapc2015isucon-150824083745-lva1-app6892/95/isucon-yapcasia-tokyo-2015-68-638.jpg?cb=1440405484)
	限られた環境（ISUCON）ではh2o（スレッド）が有利だが、Nginxの効率のいい設定が色々あるので、やってみないと分からない

- アプリケーションのチューニング
	- わかりやすい重い処理
		- 外部プロセスの起動
			- markdownのフォーマットなど
		- HTMLテンプレート処理
			- 最近は少ないので出るかは不明
		- テキスト/画像変換処理
		- RDBMS/Cacheとの接続
			- リクエストのたびに行われていると遅くなる/エラーになる
		- N+1問題
			-　見つけたら治そう
	- RDBMS/SQL
		- 心にいつもB+Treeを
		- ![](http://image.slidesharecdn.com/yapc2015isucon-150824083745-lva1-app6892/95/isucon-yapcasia-tokyo-2015-78-638.jpg?cb=1440405484)
		この処理を減らす
		- ![](http://image.slidesharecdn.com/yapc2015isucon-150824083745-lva1-app6892/95/isucon-yapcasia-tokyo-2015-81-638.jpg?cb=1440405484)
		ページングでベンチマーク（やgoogle bot）がやけに古いページまで見に来ることがある→廃棄してしまった部分はもったいない→残す

		- B+Treeをイメージして走査の距離を短く保つ
		- 捨てるデータの読み取りを最小限に（メモリに乗ってると早い


### 大事なこと

- 初期状態を記録し、いつでも戻せるようにしておく
- 変更を都度記録し、壊れる前の状態に戻しやすくする
- 前日はよく寝る
- 諦めたらそこで試合終了


## Q＆A

- Q. 一台のサーバーを一人で使うか、全員で使うべきか

	- A. 全員で使うけどわからない。提出できるのは１つ。

- Q. 幅広い知識が必要だが、どうやって学んだか

	- A. キャリアと経験。自分で作ってみる。大規模（でリクエストの多いサービス）なサービスを作っている会社に入ってみる

- Q. ページングのところ、どういう設定にすればよいか

	- A. redisで範囲を取得出来るようにしたりすると効率良くなる/捨てる部分を減らす(covering index)/isucon夏期講習（[isuconで学ぶwebアプリケーションのパフォーマンス向上のコツ](http://www.slideshare.net/kazeburo/isucon-summerclass2014action2final?ref=http://isucon.net/archives/39768356.html))

- Q. 賭けの要素はいつ判断するか

	- A. 慣れていれば最初にやってしまう (sysctlなどは最初に入れてしまっても良い)

- Q.ISUCON5の予想

	- A.僕とfujiwara組に勝たせない問題

- Q.memcacheの罠はどうやって気付いたか

	- A.簡単かなと思って入れたら予想外に難しかった
