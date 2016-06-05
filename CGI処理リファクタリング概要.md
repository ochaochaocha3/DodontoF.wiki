# 目標
* Sinatraアプリ化できるよう、CGI処理をサーバークラスから独立させる。
* CGI処理を自前で書く場合とSinatraアプリとして書く場合とで共通になる部分を抽出する。

# リクエスト〜レスポンスの流れ

リクエスト〜レスポンスの流れは以下のようにする。

1. 受信したHTTPリクエストを解析し、「HTTPリクエスト解析結果」を得る。
2. HTTPリクエスト解析結果を利用して、適切なコマンドを実行する。「HTTPレスポンス構成要素集合」が得られる。
3. HTTPレスポンス構成要素集合を利用してHTTPレスポンスを生成し、返す。

このうち 2. についてはCGI処理を自前で書く場合とSinatraアプリとして書く場合とで共通になるので、抽出する。以上で出てきた概念は以下のようにまとめる。

* HTTPリクエスト解析結果：**DodontoF::HttpRequestParseResult**クラス
* HTTPレスポンス構成要素集合：**DodontoF::HttpResponseElementSet**クラス

# HTTPリクエスト解析結果を利用したコマンド実行

CGI処理を自前で書く場合とSinatraアプリとして書く場合とで共通。**DodontoF::CommandExecutor**クラスにまとめる。

おおまかな流れは以下のとおり。

1. 「HTTPリクエスト解析結果」を元に「メッセージ」を生成する。
2. メッセージを元に「コマンド」を生成する。
3. コマンドを実行し、「レスポンス」を得る。
4. HTTPレスポンスを生成するために必要な、上記のHTTPリクエスト解析結果・メッセージ・レスポンスをまとめて「HTTPレスポンス構成要素集合」として返す。

以上で出てきた概念は以下のようにまとめる。

* HTTPリクエスト解析結果：**DodontoF::HttpRequestParseResult**クラス
* メッセージ：**DodontoF::Message**モジュール以下にまとめる。
* コマンド：**DodontoF::Command**モジュール以下にまとめる。
* レスポンス：**DodontoF::Response**モジュール以下にまとめる。
* HTTPレスポンス構成要素集合：**DodontoF::HttpResponseElementSet**クラス

メッセージ〜レスポンスは、クライアントから、WebIfから受信した場合それぞれで内容が異なるので、インターフェースを揃えて異なるクラスにする。<del datetime="2016-06-05T17:30+09:00">さらに、それらを適切に組み合わせる必要があるため、クライアントおよびWebIf用にそれぞれAbstract Factoryが必要となる。このAbstract Factoryを**DodontoF::HttpResponseElementFactory**モジュールにまとめる。</del><ins datetime="2016-06-05T17:30+09:00">適切に組み合わせるため、`[message, commandTable, responseModule]` の3要素タプルをCommandExecutorの実行メソッドの中で使う（条件はWebIfかどうかのみで、また判定は1回のみなのでクラスを作るほどではない）。</ins>

## HTTPリクエスト解析結果

![HttpRequestParseResult](images/http_request_parse_result.png)

**DodontoF::HttpRequestParseResult**クラス。主な役割はメッセージデータの格納。そのほかに以下を含める。

* HTTPメソッド
* Webインターフェース経由かどうか
* 解析時に発生した例外

さらに、HTTPメソッドがPOSTまたはGETでない場合は無効とし、エラーであることを示せるようにする。

## メッセージ

![Message module](images/message.png)

**DodontoF::Message**モジュール以下。HTTPリクエスト解析結果に含まれているメッセージデータを解釈し、主にコマンド名と引数を格納する。そのほか、HTTPレスポンス生成時に必要な以下の情報を含める。

* JSONPを使うか
* CGI広告埋め込み対策のマーカーを追加するか

メッセージデータの解釈の仕方はメッセージがクライアントからの場合とWebIfからの場合とで異なるため、インターフェースを揃えてそれぞれ異なるクラスにする。また、HTTPリクエスト解析で失敗した場合にも情報が必要となるため、Null Objectを示すクラスを作る。以下にクラス名を示す。

* クライアントからのメッセージ：**DodontoF::Message::MessageFromClient**
* WebIfからのメッセージ：**DodontoF::Message::MessageFromWebIf**
* Null Object：**DodontoF::Message::NilMessage**

## コマンド

![Command module](images/command.png)

**DodontoF::Command**モジュール以下。

### コマンドクラス
竹流さんと白茶さんが推していた、値を「返す」・「返さない」コマンドに対応する概念を導入する。Pascalに倣い、値を返すコマンドを「関数型コマンド（functional command）」、値を返さないコマンドを「手続き型コマンド（procedural command）」と呼ぶことにする。それらのクラス名を以下に示す。

* 関数型コマンド：**DodontoF::Command::FunctionalCommand**
* 手続き型コマンド：**DodontoF::Command::ProceduralCommand**

どちらもProcインスタンスを保有し、「実行する」ことができる。

### コマンド表
まず、クライアントからの場合とWebIfからの場合とで有効なコマンドの集合が異なるため、それぞれについてコマンド名と手続きの対応表を作る。対応表からコマンド名でコマンドのインスタンスを引けるようにする。それらのクラス名を以下に示す。

* クライアントコマンドの集合：**DodontoF::Command::ClientCommands**
* WebIfコマンドの集合：**DodontoF::Command::WebIfCommands**
