3.5.1から3.5.2への移行について
================================================================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

3.5.2での主な変更点
--------------------------------------------------------------------------------

3.5.2での主な変更点。

* Spring IO Platformのバージョンを1.1.1.RELEASEから1.1.3.RELEASEへバージョンアップ

Spring IO Platformのバージョンを1.1.1.RELEASEから1.1.3.RELEASEへバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring IO Platformのバージョンを1.1.1.RELEASEから1.1.3.RELEASEへバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 40 30 30

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - spring-aop
      - 4.1.4.RELEASE
      - 4.1.7.RELEASE
      -
    * - spring-beans
      - 4.1.4.RELEASE
      - 4.1.7.RELEASE
      -
    * - spring-jdbc
      - 4.1.4.RELEASE
      - 4.1.7.RELEASE
      -
    * - spring-tx
      - 4.1.4.RELEASE
      - 4.1.7.RELEASE
      -
    * - spring-core
      - 4.1.4.RELEASE
      - 4.1.7.RELEASE
      -
    * - aspectjweaber
      - 1.8.4
      - 1.8.6
      -
    * - jcl-over-slf4j
      - 1.7.8
      - 1.7.12
      -
    * - slf4j-api
      - 1.7.8
      - 1.7.12
      -
    * - logback-classic
      - 1.1.2
      - 1.1.3
      -
    * - logback-core
      - 1.1.2
      - 1.1.3
      -

3.5.1から3.5.2への移行手順
--------------------------------------------------------------------------------
移行手順は以下の通りになります。

 .. note:: **Legend**

    | **Required** : 必須手順
    | **Required by case** : 条件付き必須手順
    | **Optional** : 推奨手順
    | **-** : 必要なし

**[全般]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - Step
      - Procedure
      - Required?
    * - 1.
      - 依存ライブラリ定義(pom.xml)の更新
      - **Required**

[Step 1] 依存ライブラリ定義(pom.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

TERASOLUNA Batch Framework for Java (3.5.x)の共通ライブラリと依存ライブラリを更新してください。

.. tabularcolumns:: |p{0.35\linewidth}|p{0.25\linewidth}|p{0.25\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 35 25 25 15

    * - Library Name
      - From version
      - To version
      - Remarks
    * - TERASOLUNA Batch Framework for Java (3.5.x) Library
      - 3.5.1.RELEASE
      - **3.5.2.RELEASE**
      -
    * - Spring IO Platform
      - 1.1.1.RELEASE
      - **1.1.3.RELEASE**
      -

**[手順の必要なケース]**

この対応は必須になります。

**[変更方法]**

プロジェクトのpom.xmlを更新します。\
<properties>セクションの<terasoluna-fw-batch.version>のプロパティ値を\
3.5.1.RELEASEから3.5.2.RELEASEに変更してください。

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.5.1.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.5.2.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

<properties>セクションの<io.spring.platform.version>のプロパティ値を\
1.1.1.RELEASEから1.1.3.RELEASEに変更してください。


【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>1.1.1.RELEASE</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>1.1.3.RELEASE</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>


**[Appendix]**

ライブラリを更新する方法
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
依存ライブラリを更新するためにdistributionファイルを再作成してください。\
再作成したdistributionファイルを実行環境に配置しなおしてください。

**[参考]**

mavenコマンドを使用してdistributionファイルをを再生成しない場合は、実行時に参照するlibフォルダ(クラスパス)の依存ライブラリを更新してください。

 .. note:: **distributionファイルについて**

  | 作成したプロジェクトを実行ファイルとしてパッケージングする際に作成されるファイルです。このファイルを展開すると、実行時に必要なライブラリ(jar)がlibフォルダ配下にパッケージングされます。

 .. note:: **distributionファイルを作成する方法**

  | distributionファイルを再作成するには、```mvn package``` コマンドを実行してください。
