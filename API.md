Megalopolis API
===============

Megalopolis は JSON を使用した入出力 API を持つ。

1. [用語](#glossary)
	1. [作品](#glossary-thread)
	2. [作品集](#glossary-subject)
	3. [コメント](#glossary-comment)
	4. [評価](#glossary-evaluation)
	5. [コメント付き評価](#glossary-evaluationComment)
	6. [編集キー](#glossary-editPassword)
	7. [削除キー](#glossary-deletePassword)
	8. [投稿キー](#glossary-postPassword)
2. [利用に関する注意点](#notes)
	1. [文字コード](#notes-encoding)
	2. [URL の形式と検出](#notes-encoding)
	3. [パラメータの形式](#notes-params)
	4. [Referer](#notes-referer)
	5. [BBQ](#notes-bbq)
	6. [ホスト規制](#notes-deny)
	7. [gzip 転送](#notes-gzip)
	8. [レスポンスの形式](#notes-content)
3. [エンドポイント](#endpoints)
	1. [/config.json](#endpoints-config)
	2. [/\*.json](#endpoints-_)
	3. [/\*/\**.json](#endpoints-_-__)
	4. [/\*/\**/evaluate.json](#endpoints-_-__-evaluate)
	5. [/\*/\**/comment.json](#endpoints-_-__-comment)
	6. [/\*/\**/unevaluate.json](#endpoints-_-__-unevaluate)
	7. [/\*/\**/uncomment.json](#endpoints-_-__-uncomment)
	8. [/tag/\*/\*\*.json](#endpoints-tag-_-__)
	9. [/author/\*/\*\*.json](#endpoints-author-_-__)
	10. [/search.json](#endpoints-search)
4. [エンティティ](#entities)
	1. [Error](#entities-error)
	2. [ErrorCollection](#entities-error)
	3. [Entry](#entities-entry)
	4. [EntryList](#entities-entryList)
	5. [Comment](#entities-comment)

用語 <a id="glossary"/>
----

### 作品 <a id="glossary-thread"/>

投稿される単位。

### 作品集 <a id="glossary-subject"/>

作品のまとまり。一定数の作品が投稿されると新しい作品集が作成される。
古い作品集から作品が削除されても作品が所属する作品集番号は変動しない。

### コメント <a id="glossary-comment"/>

作品に対して閲覧者が可能なレスポンスの一つ。

### 評価 <a id="glossary-evaluation"/>

作品に対して閲覧者が可能なレスポンスの一つ。作品に点数を付ける。

### コメント付き評価 <a id="glossary-evaluationComment"/>

点数が無評価ではないコメント。

### 編集キー <a id="glossary-editPassword"/>

作品投稿時に入力可能な任意のパスワード文字列。作品の編集や削除に使用する。

### 削除キー <a id="glossary-deletePassword"/>

コメント時に入力可能な任意のパスワード文字列。コメントの削除に使用する。

### 投稿キー <a id="glossary-postPassword"/>

作品投稿時や評価時、コメント時に求められる、管理者により指定された文字列。

利用に関する注意点 <a id="notes"/>
------------------

### 文字コード <a id="notes-encoding"/>

特に指定がない場合、UTF-8 を使用する。

### URL の形式と検出 <a id="notes-url"/>

Megalopolis は設置されている場所の設定により URL 形式が変化する。
mod_rewrite がサポートされている場合直接アクセスが可能だが、それ以外の場合は
/index.php の後にアドレスを付加する PATH_INFO 形式が用いられる。判別にはまず
[/config.json](#endpoints-config) へのアクセスを試みて、404 ならば /index.php[/config.json](#endpoints-config) への
アクセスするなどが良いと思われる。

mod_rewrite の場合であっても PATH_INFO 形式を拒否するものではないので、
常に /index.php を先頭に付加しても良い。

### パラメータの形式 <a id="notes-params"/>

エンドポイントはパラメータを要求することがある。
メソッド GET の場合はクエリストリング、
POST の場合は ``application/x-www-form-urlencoded`` を使用して送信する。

### Referer <a id="notes-referer"/>

POST 時、Referer は Megalopolis の設置されている URL 以下を示すべきであり、
そうでない場合 ``不正な送信元です`` という本文を含む Error がステータスコード
403 で返される。

### BBQ <a id="notes-bbq"/>

BBQ による公開プロキシ規制に該当した場合、  
閲覧規制の場合 ``公開プロキシを使用した閲覧は規制されています``  
送信規制の場合 ``公開プロキシを使用した送信は規制されています``  
の本文を含む Error がステータスコード 403 で返される。

### ホスト規制 <a id="notes-deny"/>

設定による規制ホストに該当した場合、  
閲覧規制の場合 ``あなたのホストからの閲覧は規制されています``  
送信規制の場合 ``あなたのホストからの送信は規制されています``  
の本文を含む Error がステータスコード 403 で返される。

### gzip 転送 <a id="notes-gzip"/>

リクエストに Accept-Encoding: gzip を付加することにより、gzip 圧縮されたレスポン
スを取得できる。設定や場面によっては圧縮されない場合があるため、クライアントは
レスポンスの Content-Encoding が gzip であるかどうかをチェックすべきである。
なお、gzip 圧縮されたリクエストには対応していない。

* **r33**
  * 追加されました。以前は Accept-Encoding に gzip があっても圧縮が使用されるこ
  とはありませんでした。

### レスポンスの形式 <a id="notes-content"/>

通常は application/json でレスポンスが返されるが、エンドポイントの不存在や
バージョンの違いなどによって一部のエラーなどは text/html で HTML 文書が返される
場合がある。レスポンスの Content-Type は常に確認し、認識できない箇所で
application/json 以外が返された場合はエラーとして扱うのが良いと思われる。

エンドポイント <a id="endpoints"/>
--------------

### /config.json <a id="endpoints-config"/>

設定情報を取得する。
指定できるパラメータはない。

ステータスコード 200 で以下の形式のレスポンスが得られる。

```
interface Configuration
{
	system:
	{
		/** 設置されている Megalopolis のバージョン。 */
		megalopolis: number;
		/** 読み込めるログの Megalith のバージョン。通常は 50。 */
		megalith: number;
		/** PHP のバージョン。"5.2.6" など。 */
		php: string;
	};
	configuration:
	{
		/** 設置されている Megalopolis の名前。 */
		title: string;
		/** BBQ 適用先。"none", "read", "write", "read, write" のいずれか。 */
		bbq: string;
		/** 簡易評価が可能かどうか。 */
		pointEnabled: bool;
		/** 簡易評価で使用可能な点数。 */
		pointMap: number[];
		/** コメントが可能かどうか。 */
		commentEnabled: bool;
		/** コメント付き評価が可能かどうか。 */
		commentPointEnabled: bool;
		/** コメント付き評価で使用可能な点数。 */
		commentPointMap: number[];
		/** 管理者のみが作品を新規投稿可能かどうか。 */
		adminOnly: bool;
		/** 名前が空欄の時に表示すべき既定の名前。 */
		defaultName: string;
		/** 作品の新規投稿時に名前の入力が必須であるかどうか。 */
		requireNameOnEntry: bool;
		/** コメント時に名前の入力が必須であるかどうか。 */
		requireNameOnComment: bool;
		/** 新規投稿時に編集キーの入力が必須であるかどうか。 */
		requirePasswordOnEntry: bool;
		/** コメント時に削除キーの入力が必須であるかどうか。 */
		requirePasswordOnComment: bool;
		/** 送信時に投稿キーの入力が必須であるかどうか。*/
		requirePostPassword: bool;
		/** 作品に指定可能な分類タグの最大数。 */
		maxTags: number;
		/** 文字色が指定可能かどうか。 */
		foregroundEnabled: bool;
		/** 背景色が指定可能かどうか。 */
		backgroundEnabled: bool;
		/** 背景画像が指定可能かどうか。 */
		backgroundImageEnabled: bool;
		/** 枠色が指定可能かどうか。 */
		borderEnabled: bool;
		/** 作品集の最大作品数。 */
		subjectSplitting: number;
		/**
		 * Rate の種類。
		 * "((points + 25) / ((evals + 1) * 50)) * 10" または "average"。
		 */
		rateType: string;
		/** 作品集の最大作品数。 */
		updatePeriod: number;
		/** 最小本文バイト数。*/
		minBodySize: number;
		/** 最大本文バイト数。0 ならば無制限。 */
		maxBodySize: number;
		/** 概要が指定可能かどうか。 */
		useSummary: bool;
		/** 最大概要行数。0 ならば無制限。 */
		maxSummaryLines: number;
		/** 最大概要バイト数。0 ならば無制限。 */
		maxSummarySize: number;
		
		showTitleOnSubject: bool;
		showNameOnSubject: bool;
		showNameOnEntry: bool;
		showNameOnComment: bool;
		showTagsOnSubject: bool;
		showTagsOnEntry: bool;
		showSummaryOnSubject: bool;
		showSummaryOnEntry: bool;
		showReadCountOnSubject: bool;
		showReadCountOnEntry: bool;
		showPointOnSubject: bool;
		showPointOnEntry: bool;
		showPointOnComment: bool;
		showRateOnSubject: bool;
		showRateOnEntry: bool;
		showSizeOnSubject: bool;
		showSizeOnEntry: bool;
		showPagesOnSubject: bool;
		showPagesOnEntry: bool;
	};
}
```

* **r28**
  * configuration.updatePeriod  が追加されました。
  * configuration.showReadCountOnSubject が追加されました。
  * configuration.showReadCountOnEntry が追加されました。
* **r7**
  * configuration.borderEnabled が追加されました。

### /\*.json <a id="endpoints-_"/>

[作品集](#glossary-subject)を取得する。

\* は作品集番号である。例えば、/5.json であれば作品集 5 を取得する。
/0.json または /.json で最新の作品集を取得できる。

ステータスコード 200 で以下の形式のレスポンスが得られる。

```
interface Subject
{
	/** 作品集に所属する作品。 */
	entries: Entry[];
	/** 取得した作品集の番号。 */
	subject: number;
	/** 存在する作品集の数。 */
	subjectCount: number;
}
```

存在しない作品集番号が指定された場合ステータスコード 404 を返す。

### /\*/\*\*.json <a id="endpoints-_-__"/>

[作品](#glossary-thread)を取得する。

\* は作品集番号である。\*\* は作品番号である。

ステータスコード 200 で以下の形式のレスポンスが得られる。

```
interface Thread
{
	/** 作品情報。 */
	entry: Entry;
	/** 分類タグ。 */
	tags: string[];
	/** 変換されていない本文。 */
	body: string;
	/** 変換され、ページ分割された本文。 */
	formattedBody: string[];
	/** 変換されていないあとがき。 */
	afterword: string;
	/** 変換されたあとがき。 */
	formattedAfterword: string;
	/** 改行文字を改行タグに変換するかどうか。 */
	convertLineBreak: bool;
	/** 文字色。 */
	foreground: string;
	/** 背景色。 */
	background: string;
	/** 背景画像。 */
	backgroundImage: string;
	/** 本文枠色。 */
	border: string;
	/** 既定の方向。0 は指定なし、1 は横書き、2 は縦書きを表す。 */
	writingMode: number;
	/** 簡易評価の合計得点。 */
	nonCommentEvaluation: number;
	/** コメント。 */
	comments: Comment[];
}
```

実際のところ、作品集番号は問わないため、作品集番号に常に 0 を指定しても良い。

body または afterword は禁止タグの置き換えやページ分割などの処理がされず、ユーザの入力したテキストがそのまま格納されており、
また改行文字も改行タグに変換されていないため、HTML 出力への利用には適切な変換処理を要する。
formattedBody および formattedAfterword は禁止タグの置き換えや改行文字の変換もされているので、通常はこちらを利用すると良い。

存在しない作品番号が指定された場合ステータスコード 404 で [Error](#entities-error) を返す。
設定により閲覧が不可能な場合、作品の存在に関わらずステータスコード 403 を返す。

* **r17**
  * formattedBody が追加されました。
  * formattedAfterword が追加されました。

### /\*/\*\*/evaluate.json <a id="endpoints-_-__-evaluate"/>

作品を[評価](#glossary-evaluation)する。

\* は作品集番号である。\*\* は作品番号である。

メソッド POST にて以下のパラメータを要求する。

* **point**
  点数。[/config.json](#endpoints-config) の configuration.pointMap より選択可能な値でなければならず、
  それ以外の場合エラーとなる。
* **postPassword**
  [投稿キー](#glossary-postPassword)。投稿キーが存在しない場合不要である。

ステータスコード 200 で以下の形式のレスポンスが得られる。

```
interface EvaluationResponse
{
	/**
	 * 評価識別番号。削除に使用する。
	 * @type Number
	 */
	id: number;
	/** Unix time で表される投稿日時。 */
	dateTime: number;
	/** 得点。 */
	point: number;
}
```

評価識別番号は他のレスポンスからは取得できず、主にその場での評価の取り消しに使用
することを想定している。

作品が存在しない場合、ステータスコード 404 で [Error](#entities-error) を返す。
送信内容に不備がある場合、ステータスコード 400 で [ErrorCollection](#entities-error) を返す。

### /\*/\*\*/comment.json <a id="endpoints-_-__-comment"/>

作品に[コメント](#glossary-comment)または[コメント付き評価](#glossary-evaluationComment)をする。

\* は作品集番号である。\*\* は作品番号である。

メソッド POST にて以下のパラメータを要求する。

* **name**
  名前。
* **mail**
  メールアドレス。
* **body**
  本文。
* **point**
  点数。[/config.json](#endpoints-config) の configuration.commentPointMap より選択可能な値でなければ
  ならず、それと 0 以外の場合エラーとなる。0 の場合、無評価となる。
* **password**
  [削除キー](#glossary-deletePassword)。
* **postPassword**
  [投稿キー](#glossary-postPassword)。投稿キーが存在しない場合不要である。

ステータスコード 200 で以下の形式のレスポンスが得られる。

```
interface CommentResult extends Comment
{
	/** コメントの番号。 */
	num: number;
	/** 変換済みの本文。 */
	formattedBody: string;
	/** 削除に使用可能な URL。 */
	deleteAction: string;
}
```

作品が存在しない場合、ステータスコード 404 で [Error](#entities-error) を返す。
送信内容に不備がある場合、ステータスコード 400 で [ErrorCollection](#entities-error) を返す。

### /\*/\*\*/unevaluate.json <a id="endpoints-_-__-unevaluate"/>

[評価](#glossary-evaluation)を削除する。

\* は作品集番号である。\*\* は作品番号である。

メソッド POST にて以下のパラメータを要求する。

* **id**
  評価識別番号。

ステータスコード 200 で null が得られる。

パスワードは要求しないが、評価と同一の送信元からしか削除できない。

作品や評価が存在しない場合、ステータスコード 404 で [Error](#entities-error) を返す。
指定された評価と送信元が一致しない場合、ステータスコード 403 で [Error](#entities-error) を返す。

### /\*/\*\*/uncomment.json <a id="endpoints-_-__-uncomment"/>

[コメント](#glossary-comment)または[コメント付き評価](#glossary-evaluationComment)を削除する。

\* は作品集番号である。\*\* は作品番号である。

メソッド POST にて以下のパラメータを要求する。

* **id**
  コメント識別番号。
* **password**
  コメント時に設定した[削除キー](#glossary-deletePassword)。

ステータスコード 200 で null が得られる。

作品や評価が存在しない場合、ステータスコード 404 で [Error](#entities-error) を返す。
認証に失敗した場合、ステータスコード 401 で [Error](#entities-error) を返す。

* **r33**
  * 認証失敗の際にステータスコード 401 で [Error](#entities-error) を返すようになりました。
  以前はステータスコード 200 で text/html 文書を返していました。

### /tag/\*/\*\*.json <a id="endpoints-tag-_-__"/>

分類タグ別の作品一覧を取得する。

\* は URL エンコードされた分類タグである。  
ただし、/ は %2F ではなく %252F とエンコードされるべきである。

\*\* はページ番号である。最小値は 1。
省略可能であるが、タグ文字列を / で分割した最後の要素が数字のみで構成される場合、
曖昧性の排除のためページ番号を省略するべきではない。

数字のみの分類タグや、/ 区切りの日付の分類タグなどがあった場合当てはまる。

ステータスコード 200 で [EntryList](#entities-entryList) 形式のレスポンスが得られる。

指定された分類タグがつけられた作品がない場合、ステータスコードは変わらないが、
空の一覧が得られる。

設定により作品の閲覧が不可能な場合、ステータスコード 403 を返す。

### /author/\*/\*\*.json <a id="endpoints-author-_-__"/>

作者別の作品一覧を取得する。

\* は URL エンコードされた作者名である。
ただし、/ は %2F ではなく %252F とエンコードされるべきである。

\*\* はページ番号である。最小値は 1。
省略可能であるが、作者名を / で分割した最後の要素が数字のみで構成される場合、
曖昧性の排除のためページ番号を省略するべきではない。

ステータスコード 200 で [EntryList](#entities-entryList) 形式のレスポンスが得られる。

指定された作者による作品がない場合、ステータスコードは変わらないが、
空の一覧が得られる。

設定により作品の閲覧や作者の表示が不可能な場合、ステータスコード 403 を返す。

### /search.json <a id="endpoints-search"/>

作品の検索結果を取得する。

メソッド GET または POST にて以下のパラメータを要求する。

* **query**
  作品名、作者名、分類タグ、本文検索文字列。

以下のパラメータを追加で使用できる。

* **title**
  作品名検索文字列。
* **name**
  作者名検索文字列。
* **tag**
  分類タグ検索文字列。
* **evalBegin**
  評価数の下限。整数。
* **evalEnd**
  評価数の上限。整数。
* **pointsBegin**
  得点の下限。整数。
* **pointsEnd**
  得点の上限。整数。
* **dateTimeBegin**
  投稿日時の下限。yyyy-MM-dd 形式の文字列。
* **dateTimeEnd**
  投稿日時の上限。yyyy-MM-dd 形式の文字列。

ステータスコード 200 で [EntryList](#entities-entryList) 形式のレスポンスが得られる。
各種検索文字列は検索ワードの先頭に - をつけることで結果から除外する NOT 検索が
使用可能である。

設定により作品の閲覧が不可能な場合、ステータスコード 403 を返す。

* **r32**
  * NOT 検索が追加されました。
* **r6**
  * 追加されました。以前は text/html 文書を返していました。

エンティティ <a id="entities"/>
------------

頻繁に使用される連想配列の形式。

### Error <a id="entities-error"/>

何らかの原因により指定されたリソースを取得できなかったり、指定された操作を完了
できなかったとき等に返されるオブジェクト。大抵の場合、HTTP エラーコードとともに
返される。

```
interface Error
{
	/** エラーメッセージ。 */
	error: string;
}
```

### ErrorCollection <a id="entities-errorCollection"/>

送信内容に対するエラーなど、複数のメッセージを含むことがある場合に使用される。

```
interface ErrorCollection
{
	/** エラーメッセージの配列。 */
	error: string[];
}
```

### Entry <a id="entities-entry"/>

作品情報を表すオブジェクト。

```
interface Entry
{
	/** 作品番号。 */
	id: number;
	/** 作品集番号。 */
	subject: number;
	/** 作品名。 */
	title: string;
	/** 作者名。 */
	name: string;
	/** 概要。 */
	summary: string;
	/** リンク。 */
	link: stirng;
	/** メールアドレス。 */
	mail: string;
	/** Unix time で表される投稿日時。 */
	dateTime: number;
	/** Unix time で表される更新日時。 */
	lastUpdate: number;
	/** ページ数。 */
	pageCount: number;
	/** KB で表される容量。 */
	size: number;
	/** 総得点数。 */
	points: number;
	/** 総レスポンス数。コメントおよび簡易評価を合わせた数。 */
	responseCount: number;
	/** コメント数。 */
	commentCount: number;
	/** 総評価数。 */
	evaluationCount: number;
	/** 閲覧数。 */
	readCount: number;
	/** 分類タグ。 */
	tags: string[];
}
```

各フィールドは表示設定により非表示とされた場合 null になることがある。

コメント付き評価のみの数は
```
commentedEvaluationCount = commentCount - (responseCount - evaluationCount);
```
で得られる。

* **r30**
  * tags が追加されました。

### EntryList <a id="entities-entryList"/>

ページ数を持つ、作品一覧を表すオブジェクト。

```
interface EntryList
{
	/** 作品の一覧。 */
	entries: Entry[];
	/** 取得したページの番号。 */
	page: number;
	/** 存在するページの数。 */
	pageCount: number;
}
```

### Comment <a id="entities-comment"/>

コメントを表すオブジェクト。

```
interface Comment
{
	/** コメント識別番号。 */
	id: number;
	name: string;
	mail: string;
	/** 変換されていない本文。 */
	body: string;
	/** Unix time で表される投稿日時。 */
	dateTime: number;
	/** 評価点数。評価付きコメントでない場合は null。 */
	evaluation: number;
}
```

各フィールドは表示設定により非表示とされた場合 null になることがある。