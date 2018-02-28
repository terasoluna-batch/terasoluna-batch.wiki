3.6.2から3.6.4への移行について
================================================================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

3.6.4の概要
--------------------------------------------------------------------------------

本リリースの主な変更点は以下となります。

* Spring IO PlatformのバージョンをAthens-SR2からBrussels-SR5へバージョンアップ
* Spring Frameworkのバージョンを4.3.14へバージョンアップ
* MyBatisのバージョンを3.4.2から3.4.5へバージョンアップ
* 非同期ジョブ実行時のBean初期処理を同期化
* ファイル操作機能内で使用しているHashMap型をConcurrentHashMap型に修正

Spring IO PlatformのバージョンをAthens-SR2からBrussels-SR5へ、Spring Frameworkのバージョンを4.3.14へバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring IO PlatformのバージョンをAthens-SR2からBrussels-SR5へバージョンアップしています。\
Spring Frameworkのバージョンを4.3.14.RELEASEへバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。


.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - spring-aop
      - 4.3.5.RELEASE
      - 4.3.14.RELEASE
      -
    * - spring-beans
      - 4.3.5.RELEASE
      - 4.3.14.RELEASE
      -
    * - spring-context
      - 4.3.5.RELEASE
      - 4.3.14.RELEASE
      -
    * - spring-core
      - 4.3.5.RELEASE
      - 4.3.14.RELEASE
      -
    * - spring-expression
      - 4.3.5.RELEASE
      - 4.3.14.RELEASE
      -
    * - spring-jdbc
      - 4.3.5.RELEASE
      - 4.3.14.RELEASE
      -
    * - spring-tx
      - 4.3.5.RELEASE
      - 4.3.14.RELEASE
      -
    * - jcl-over-slf4j
      - 1.7.22
      - 1.7.25
      -
    * - slf4j-api
      - 1.7.22
      - 1.7.25
      -
    * - logback-classic
      - 1.1.8
      - 1.1.11
      -
    * - logback-core
      - 1.1.8
      - 1.1.11
      -
    * - jboss-logging
      - 3.3.0.Final
      - 3.3.1.Final
      -
    * - aspectjweaver
      - 1.8.7
      - 1.8.10
      -
    * - classmate
      - 1.3.3
      - 1.3.4
      -
    * - commons-beanutils
      - 1.9.3
      - 1.9.3
      -
    * - commons-lang3
      - 3.4
      - 3.5
      -
    * - hibernate-validator
      - 5.2.4.Final
      - 5.3.5.Final
      -

MyBatisのバージョンを3.4.2から3.4.5へバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
MyBatisのバージョンを3.4.2から3.4.5へバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。

.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - mybatis
      - 3.4.2
      - 3.4.5
      -

ファイル操作機能内で使用しているHashMap型をConcurrentHashMap型に修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ファイル操作機能内で使用しているHashMap型をConcurrentHashMap型に修正しています。\
この修正によりスレッドセーフとなるため、マルチスレッドで処理を行う場合に発生する不具合が抑制されます。


非同期ジョブ実行時のBean初期処理を同期化
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
非同期ジョブ実行時のBean初期処理を同期化するように修正しています。\
この修正によりスレッドセーフとなるため、マルチスレッドで処理を行う場合に発生する不具合が抑制されます。

3.6.2から3.6.4への移行手順
--------------------------------------------------------------------------------

**[全般]**

移行手順は以下の通りになります。

 .. note:: **必要性の凡例**

    | **必須** : 3.6.2からの移行で対応が必須となる手順です。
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
      - 3.6.2.RELEASE
      - **3.6.4.RELEASE**
      -
    * - Spring IO Platform
      - Athens-SR2
      - **Brussels-SR5**
      -
    * - mybatis
      - 3.4.2
      - **3.4.5**
      -

**[手順の必要なケース]**

この対応は必須です。

**[変更方法]**

プロジェクトのpom.xmlを更新します。

* <properties>セクションの<terasoluna-fw-batch.version>のプロパティ値を\
  3.6.2.RELEASEから3.6.4.RELEASEに変更してください。

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.6.2.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.6.4.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

* <properties>セクションに<spring-framework-bom.version>のプロパティを\
  4.3.14.RELEASEで追加してください。

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <spring-framework-bom.version>4.3.14.RELEASE</spring-framework-bom.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

* <dependencyManagement>セクションにio.spring.platformのplatform-bomより前に\
  org.springframeworkのspring-framework-bomをdependencyとして追加してください。

【変更前】

.. code-block:: xml

  <dependencyManagement>
      <dependencies>
          <dependency>
              <groupId>io.spring.platform</groupId>
              <artifactId>platform-bom</artifactId>
              <version>${io.spring.platform.version}</version>
              <type>pom</type>
              <scope>import</scope>
          </dependency>
          <!-- omitted -->
      </dependencies>
  </dependencyManagement>

【変更後】

.. code-block:: xml

  <dependencyManagement>
      <dependencies>
          <dependency>
              <groupId>org.springframework</groupId>
              <artifactId>spring-framework-bom</artifactId>
              <version>${spring-framework-bom.version}</version>
              <type>pom</type>
              <scope>import</scope>
          </dependency

          <dependency>
              <groupId>io.spring.platform</groupId>
              <artifactId>platform-bom</artifactId>
              <version>${io.spring.platform.version}</version>
              <type>pom</type>
              <scope>import</scope>
          </dependency>
          <!-- omitted -->
      </dependencies>
  </dependencyManagement>

* <properties>セクションの<io.spring.platform.version>のプロパティ値を\
  Athens-SR2からBrussels-SR5に変更してください。


【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>Athens-SR2</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>Brussels-SR5</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

* <properties>セクションの<mybatis.version>のプロパティ値を\
  3.4.2から3.4.5に変更してください。


【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <mybatis.version>3.4.2</mybatis.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <mybatis.version>3.4.5</mybatis.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>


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
