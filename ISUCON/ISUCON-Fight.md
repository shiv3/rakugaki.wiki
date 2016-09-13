# ISUCONのアレ2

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


# ISUCON5 予選

- 9月26日(土)、27日(日)の二日
- 10時〜18時
- 出題トレジャーデータ

## 内容

- 高負荷に耐えられるSNSコミュニティサイト「ISUxi」
- 予選はGoogle Cloud Platform(GCP)のCompute Engineを利用
出題者側で作成したお題アプリ、ベンチマークツールが乗ったマシンイメージを公開
- 各参加チームが自分のGCPアカウントでそのマシンイメージを起動
- 出題者側で発行したAPI key(文字列) を入力してベンチマークツールを設定

## 予選出題「ISUxi」

- N+1問題
- /(root)ページ

## N+1

get /　で二箇所

- ```SELECT * FROM entries ORDER BY created_at DESC LIMIT 1000```した日記エントリのすべてのuser_idに対してis_friend?()を行っている部分
- ```SELECT * FROM comments ORDER BY created_at DESC LIMIT 1000```したコメントのuser_idのすべてのuser_idに対してis_friend?()を行っている部分

→解答

- 公式解答（via [講評](http://isucon.net/archives/45627361.html)）
>これらはuser_idに紐付くデータなのでSQLでJOINすることで呼び出しを無くすことができます。もしくは、usersテーブルの内容を変更する機能がないことに気づけば、usersテーブルは5000件しかデータがなかったので全件キャッシュすることでクエリの呼び出しを無くすことも可能でした。また、「友だちをやめる」機能がなかったのでrelationsテーブルも初期データ約50万件(約60MB)を全件キャッシュすることでクエリの呼び出しを抑えることが可能でした。

- 予選4位(via [眠すぎて明日が見えない](http://macotasu.hatenablog.jp/entry/2015/09/28/190442 ))
>friendsは数しか必要ないのでcountするようにする
LIMIT 1000で取ってきている処理をよしなに直す
entriesはページ上でcontentを使ってないので、titleだけ取ってくるようにする
>- userのデータはプロセスキャッシュに乗せてN+1の箇所でクエリが飛ばないようにする
>- friendsはoneだけつかって取ってくるようにする

- 予選一位(via [ISUCON5予選で最高スコア1万弱を出しました](http://do7be.hatenablog.com/entry/2015/09/28/003147))




[chatzmers](http://macotasu.hatenablog.jp/entry/2015/09/28/190442)
- InnoDB => MyISAM変更
- Gazelleを使うようにする
- userのデータはプロセスキャッシュに乗せてN+1の箇所でクエリが飛ばないようにする
- friendsはoneだけつかって取ってくるようにする
- Nginxで静的ファイルを返すようにする
