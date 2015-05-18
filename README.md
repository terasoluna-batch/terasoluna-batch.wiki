terasoluna-batch-wiki
===============

[Githubのterasoluna-batchのWiki](https://github.com/terasoluna-batch/terasoluna-batch/wiki)を内部でメンテナンスするためのリポジトリ

移行手順書
----------
3.5.xのテンプレートは[こちら](http://10.68.254.64:8888/terasoluna-batch/terasoluna-batch-wiki/blob/master/template/Migration-Guide-3.5.x_ja.rst)

$old version$、$new version$は対象バージョンに置換してください。
移行手順は、必須／条件付き必須／推奨手順でそれぞれ別に用意しています。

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
Home.rstのリンクが切れているが、これは切れたままでよい
(terasoluna-gfw-wikiのリポジトリでも同様に切れているが、
Githubにアップロードされているものはリンクが有効)