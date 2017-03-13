3.6.1から3.6.2への移行について
================================================================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

3.6.2の概要
--------------------------------------------------------------------------------

本リリースの主な変更点は以下となります。

* Spring IO Platformのバージョンを2.0.5.RELEASEからAthens-SR2へバージョンアップ
* MyBatisのバージョンを3.3.1から3.4.2へバージョンアップ
* Mybatis3のプロパティdefaultFetchSizeに1000を初期設定
* DataSourceTransactionManagerのプロパティrollbackOnCommitFailureにtrueを初期設定
* ファイルアクセス機能のカラム分割に関する不具合を修正

Spring IO Platformのバージョンを2.0.5.RELEASEからAthens-SR2へバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring IO Platformのバージョンを2.0.5.RELEASEからAthens-SR2へバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。


.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - spring-aop
      - 4.2.6.RELEASE
      - 4.3.5.RELEASE
      -
    * - spring-beans
      - 4.2.6.RELEASE
      - 4.3.5.RELEASE
      -
    * - spring-context
      - 4.2.6.RELEASE
      - 4.3.5.RELEASE
      -
    * - spring-core
      - 4.2.6.RELEASE
      - 4.3.5.RELEASE
      -
    * - spring-expression
      - 4.2.6.RELEASE
      - 4.3.5.RELEASE
      -
    * - spring-jdbc
      - 4.2.6.RELEASE
      - 4.3.5.RELEASE
      -
    * - spring-tx
      - 4.2.6.RELEASE
      - 4.3.5.RELEASE
      -
    * - jcl-over-slf4j
      - 1.7.21
      - 1.7.22
      -
    * - slf4j-api
      - 1.7.21
      - 1.7.22
      -
    * - logback-classic
      - 1.1.7
      - 1.1.8
      -
    * - logback-core
      - 1.1.7
      - 1.1.8
      -
    * - classmate
      - 1.1.0
      - 1.3.3
      -
    * - commons-beanutils
      - 1.9.2
      - 1.9.3
      -
    * - commons-lang3
      - 3.3.2
      - 3.4
      -

MyBatisのバージョンを3.3.1から3.4.2へバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
MyBatisのバージョンを3.3.1から3.4.2へバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。

.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - mybatis
      - 3.3.1
      - 3.4.2
      -
    * - mybatis-spring
      - 1.2.5
      - 1.3.1
      -

Mybatis3のプロパティdefaultFetchSizeに1000を初期設定
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Mybatis3のプロパティdefaultFetchSizeに初期設定を追加しています。\
defaultFetchSizeの設定を行わない場合、JDBCドライバのデフォルト設定が使用されます。\
例えば、PostgreSQLのJDBCドライバを使用した際のデフォルト設定では全権取得となるため、OutOfMemoryErrorが発生する可能性があります。\
この設定により、JDBCドライバのデフォルト設定が使用されることに起因するOutOfMemoryErrorの発生が抑制されます。

DataSourceTransactionManagerのプロパティrollbackOnCommitFailureにtrueを初期設定
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
DataSourceTransactionManagerのプロパティrollbackOnCommitFailureに初期設定を追加しています。\
この設定をすることでRDBMSはトランザクションのcommitフェーズでエラーが発生した場合にロールバックを試みます。\
この設定により、トランザクションのcommitフェーズでエラーが発生した場合の暗黙コミットの実行が抑制されます。

ファイルアクセス機能のカラム分割に関する不具合を修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ファイルアクセス機能のVariableFileLineIteratorにてカラム分割を行う際に、区切り文字として正規表現において意味を持つ文字列(パイプライン("|")など)を指定すると正しくカラム分割されない不具合を修正しました。

3.6.1から3.6.2への移行手順
--------------------------------------------------------------------------------

**[全般]**

移行手順は以下の通りになります。

 .. note:: **必要性の凡例**

    | **必須** : 3.6.1からの移行で対応が必須となる手順です。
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
      - 3.6.1.RELEASE
      - **3.6.2.RELEASE**
      -
    * - Spring IO Platform
      - 2.0.5.RELEASE
      - **Athens-SR2**
      -
    * - mybatis
      - 3.3.1
      - **3.4.2**
      -
    * - mybatis-spring
      - 1.2.5
      - **1.3.1**
      -

**[手順の必要なケース]**

この対応は必須です。

**[変更方法]**

プロジェクトのpom.xmlを更新します。

* <properties>セクションの<terasoluna-fw-batch.version>のプロパティ値を\
  3.6.1.RELEASEから3.6.2.RELEASEに変更してください。

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.6.1.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.6.2.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

* <properties>セクションの<io.spring.platform.version>のプロパティ値を\
  2.0.5.RELEASEからAthens-SR2に変更してください。


【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>2.0.5.RELEASE</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>Athens-SR2</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

* <properties>セクションの<mybatis.version>のプロパティ値を3.3.1から3.4.2、\
  <mybatis-spring.version>のプロパティ値を1.2.5から1.3.1に変更してください。


【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <mybatis.version>3.3.1</mybatis.version> <!-- ### Need to edit ### -->
      <mybatis-spring.version>1.2.5</mybatis-spring.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <mybatis.version>3.4.2</mybatis.version> <!-- ### Need to edit ### -->
      <mybatis-spring.version>1.3.1</mybatis-spring.version> <!-- ### Need to edit ### --> -->
  <!-- omitted -->
  </properties>

[Step 2] MyBatis3設定ファイル(mybatis-config.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

プロパティdefaultFetchSizeの初期設定を追加してください。

**[手順の必要なケース]**

この対応は推奨です。

**[変更方法]**

プロジェクトのmybatis-config.xmlを更新します。

* <settings>セクションに<setting name="defaultFetchSize" value="1000" />を追加してください。

【設定例】

.. code-block:: xml

  <settings>
      <setting name="cacheEnabled" value="true" />
      <setting name="lazyLoadingEnabled" value="true" />
      <setting name="localCacheScope" value="STATEMENT" />
      <setting name="defaultFetchSize" value="1000" /> <!-- ### Need to add ### -->
  </settings>

[Step 3] 管理用データソース設定(AdminDataSource.xml)、データソース設定(dataSource.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

プロパティrollbackOnCommitFailureの初期設定を追加してください。

**[手順の必要なケース]**

この対応は推奨です。

**[変更方法]**

プロジェクトのAdminDataSource.xml、dataSource.xmlを更新します。

* トランザクションマネージャのBean定義に<property name="rollbackOnCommitFailure" value="true" />を追加してください。

【設定例】(AdminDataSource.xml)

.. code-block:: xml

  <bean id="adminTransactionManager"
      class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
      <property name="dataSource" ref="adminDataSource" />
      <property name="rollbackOnCommitFailure" value="true" /> <!-- ### Need to add ### -->
  </bean>

【設定例】(dataSource.xml)

.. code-block:: xml

  <bean id="transactionManager"
      class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
      <property name="dataSource" ref="dataSource" />
      <property name="rollbackOnCommitFailure" value="true" /> <!-- ### Need to add ### -->
  </bean>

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
