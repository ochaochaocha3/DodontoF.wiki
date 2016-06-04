# 目標
* Sinatraアプリ化できるよう、CGI処理をサーバークラスから独立させる。
* CGI処理を自前で書く場合とSinatraアプリとして書く場合とで共通になる部分を抽出する。

# リクエスト〜レスポンスの流れ

正常時は以下のようにする。

1. 受信したHTTPリクエストを解析する。
2. HTTPリクエスト解析結果を利用して、適切なコマンドを実行する。
3. HTTPレスポンスとして返す。

このうち 2. についてはCGI処理を自前で書く場合とSinatraアプリとして書く場合とで共通になるので、抽出する。

# HTTPリクエスト解析結果を利用したコマンド実行

CGI処理を自前で書く場合とSinatraアプリとして書く場合とで共通。**DodontoF::CommandExecutor**クラスにまとめる。

おおまかな流れは以下のとおり。

1. 「HTTPリクエスト解析結果」を元に「メッセージ」を生成する。
2. メッセージを元に「コマンド」を生成する。
3. コマンドを実行し、「レスポンス」を得る。
4. HTTPレスポンスを生成するために必要な、上記のHTTPリクエスト解析結果・メッセージ・レスポンスをまとめて「HTTPレスポンス構成要素集合」として返す。

* HTTPリクエスト解析結果：**DodontoF::HttpRequestParseResult**クラス
* メッセージ：**DodontoF::Message**モジュール以下にまとめる。
* コマンド：**DodontoF::Command**モジュール以下にまとめる。
* レスポンス：**DodontoF::Response**モジュール以下にまとめる。
* HTTPレスポンス構成要素集合：**DodontoF::HttpResponseElementSet**クラス

メッセージ〜レスポンスは、クライアントから、WebIfから受信した場合それぞれで内容が異なるのでサブクラス化する。さらに、それらを適切に組み合わせる必要があるため、クライアントおよびWebIf用にそれぞれAbstractFactoryが必要となる。このAbstract Factoryを**DodontoF::HttpResponseElementFactory**モジュールにまとめる。