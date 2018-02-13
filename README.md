terasoluna-batch-wiki
===============

[Githubのterasoluna-batchのWiki](https://github.com/terasoluna-batch/terasoluna-batch/wiki)を内部でメンテナンスするためのリポジトリ

移行手順書
----------
3.5.xのテンプレートは[こちら](http://10.68.254.64:8888/terasoluna-batch/terasoluna-batch-wiki/blob/master/Migration-Guide-3.x/template/Migration-Guide-3.5.x_ja.rst)

$old version$、$new version$は対象バージョンに置換してください。
移行手順は、必須／条件付き必須／推奨手順／任意手順でそれぞれ別に用意しています。

※原則、Server Frameworkの移行ガイドとスタイルをあわせます。

簡易的な確認方法
----------
1.Sphinxがインストールされていなければ、[こちら](http://10.68.254.64:8888/terasolunaorg/development-documents/tree/master/Sphinx)を参考にインストールする。
2.このリポジトリをクローンする
3.`make.bat`があるフォルダで、コマンドプロンプトから`make html`を実施
4.`_build/html`フォルダ内にhtmlファイルが出力される。

※実際にGithubにアップロードする際は、rstファイルのままアップロードされる。


その他
----------
* Home.rstのリンクが切れているが、これは切れたままでよい
  (terasoluna-gfw-wikiのリポジトリでも同様に切れているが、
  Githubにアップロードされているものはリンクが有効)

* `list-table`表の列の幅は`widths:`を使用して変更する。
  全体で100(%)になるように調節すること。
  ただし、適当な箇所で表内に改行を入れること。
  (GitHubのWiki上で広がって見える可能性があるため)

```
.. list-table::
    :widths: 50 50

    * - 改行しない場合
      - | 改行する
        | 場合の例

```

* ページ内でリンクを貼る場合は、見出しに対してリンクを貼る。
`.. anchor:`を使用してもGitHubのWikiではリンクされない。

```rst

[Step 1] xxx
=============

「`[Step 1] xxx`_」で実施した・・・

```

* NoteやWarningはGitHubのWikiではキレイに表示されない。
1つ半角スペースを入れて一段下げること。


```rst

 .. note:: **タイトル**

    | 本文1
    | 本文2

```

* ブロック要素が続く場合は間に「\」(半角バックスラッシュ)を入れないと、
  GitHubでは要素が一緒になって表示されてしまう。

```rst

 .. note:: **タイトル1**

    | 本文1
    | 本文2

\

 .. note:: **タイトル2**

    | 本文1
    | 本文2

```

