3.6.0から3.6.1への移行について
================================================================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

3.6.1の概要
--------------------------------------------------------------------------------

本リリースの主な変更点は以下となります。

* Spring IO Platformのバージョンを2.0.1.RELEASEから2.0.5.RELEASEへバージョンアップ
* MyBatisのバージョンを3.3.0から3.3.1へバージョンアップ

Spring IO Platformのバージョンを2.0.1.RELEASEから2.0.5.RELEASEへバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring IO Platformのバージョンを2.0.1.RELEASEから2.0.5.RELEASEへバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。


.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - spring-aop
      - 4.2.4.RELEASE
      - 4.2.6.RELEASE
      -
    * - spring-beans
      - 4.2.4.RELEASE
      - 4.2.6.RELEASE
      -
    * - spring-context
      - 4.2.4.RELEASE
      - 4.2.6.RELEASE
      -
    * - spring-core
      - 4.2.4.RELEASE
      - 4.2.6.RELEASE
      -
    * - spring-expression
      - 4.2.4.RELEASE
      - 4.2.6.RELEASE
      -
    * - spring-jdbc
      - 4.2.4.RELEASE
      - 4.2.6.RELEASE
      -
    * - spring-tx
      - 4.2.4.RELEASE
      - 4.2.6.RELEASE
      -
    * - hibernate-validator
      - 5.2.2.Final
      - 5.2.4.Final
      -
    * - jcl-over-slf4j
      - 1.7.13
      - 1.7.21
      -
    * - slf4j-api
      - 1.7.13
      - 1.7.21
      -
    * - logback-classic
      - 1.1.3
      - 1.1.7
      -
    * - logback-core
      - 1.1.3
      - 1.1.7
      -

MyBatisのバージョンを3.3.0から3.3.1へバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
MyBatisのバージョンを3.3.0から3.3.1へバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。

.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - mybatis
      - 3.3.0
      - 3.3.1
      -
    * - mybatis-spring
      - 1.2.3
      - 1.2.5
      -

3.6.0から3.6.1への移行手順
--------------------------------------------------------------------------------

**[全般]**

移行手順は以下の通りになります。

 .. note:: **必要性の凡例**

    | **必須** : 3.6.0からの移行で対応が必須となる手順です。
    | **条件付き必須** : 特定の機能・設定が使用されている場合に限り、対応が必須となる手順です。
    | **推奨** : 対応しない場合であっても動作には影響を与えませんが、今後の保守の観点から対応すべき手順です。
    | **任意** : 対応しない場合であっても動作には影響を与えない、任意の手順です。

.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - 手順
      - 手続き
      - 必要性
    * - 1.
      - 依存ライブラリ定義(pom.xml)の更新
      - **必須**

[Step 1] 依存ライブラリ定義(pom.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

TERASOLUNA Batch Framework for Javaの共通ライブラリと依存ライブラリを更新してください。

.. list-table::
    :header-rows: 1
    :widths: 35 25 25 15

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - TERASOLUNA Batch Framework for Java Library
      - 3.6.0.RELEASE
      - **3.6.1.RELEASE**
      -
    * - Spring IO Platform
      - 2.0.1.RELEASE
      - **2.0.5.RELEASE**
      -


**[手順の必要なケース]**

この対応は必須です。

**[変更方法]**

プロジェクトのpom.xmlを更新します。

* <properties>セクションの<terasoluna-fw-batch.version>のプロパティ値を\
  3.6.0.RELEASEから3.6.1.RELEASEに変更してください。

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.6.0.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.6.1.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

* <properties>セクションの<io.spring.platform.version>のプロパティ値を\
  2.0.1.RELEASEから2.0.5.RELEASEに変更してください。


【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>2.0.1.RELEASE</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>2.0.5.RELEASE</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>


**[Appendix]**

ライブラリを更新する方法
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
依存ライブラリを更新するためにdistributionファイルを再作成してください。\
再作成したdistributionファイルを実行環境に配置しなおしてください。また、併せて実行時のクラスパスを設定するshell、又はbatファイルをバージョンアップ後のライブラリが読み込まれるように修正してください。

**[参考]**

mavenコマンドを使用してdistributionファイルを再生成しない場合は、実行時に参照するlibフォルダ(クラスパス)の依存ライブラリを更新してください。

 .. note:: **distributionファイルについて**

    | 作成したプロジェクトを実行ファイルとしてパッケージングする際に作成されるファイルです。このファイルを展開すると、実行時に必要なライブラリ(jar)がlibフォルダ配下に配置されています。

\

 .. note:: **distributionファイルを作成する方法**

    | distributionファイルを再作成するには、``mvn package`` コマンドを実行してください。
