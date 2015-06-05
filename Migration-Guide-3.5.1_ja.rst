3.5.0から3.5.1への移行について
================================================================================

.. only:: html
 
 .. contents:: 目次
    :depth: 2
    :local:

3.5.1での主な変更点
--------------------------------------------------------------------------------

3.5.1での主な変更点。

* FastFileUtility#copyFileの不具合を修正
* ファイルアクセス機能の上書き設定フラグに関する不具合を修正
* 入力チェック機能の不具合を修正
* 入力データ取得機能(コレクタ)を使用しDBからデータを取得する際にDAOから例外が発生した場合の挙動を修正

FastFileUtility#copyFileの不具合を修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
FastFileUtility#copyFileを使用して約2GB以上のファイルをコピーできなかった不具合を修正しました。

ファイルアクセス機能の上書き設定フラグに関する不具合を修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ファイルアクセス機能の各種FileUpdateDAOまたは各種FileLineWriterを使用してファイル出力を行う際、\
ファイル行オブジェクトのファイル上書きフラグの設定では上書きになっていても\
(@FileFormatアノテーションで、「overWriteFlg = true」を明示的に指定していても)、\
File#delete処理に失敗する状況では、既存のファイルに追記してしまっていた不具合を修正しました。

入力チェック機能の不具合を修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
1.EL式を使用したメッセージを出力する検証アノテーションを使用した入力チェックで入力エラーが発生した場合、\
EL式を評価できず、例外が発生していた不具合を修正しました。

出力される例外

.. code-block:: java

  [WAL025007] An exception occurred.
  jp.terasoluna.fw.exception.SystemException: 
  // omitted
    Caused by: java.lang.NoSuchMethodError: javax.el.ELContext.notifyBeforeEvaluation(Ljava/lang/String;)V

2.入力チェックの@CreditCardNumberを使用した入力チェックでエラーが発生した場合、\
不要なWARNメッセージが出力されていたのを修正しました。

出力されるWARNメッセージ

.. code-block:: java

  HV000129: EL expression '${value}' references an unknown property
  javax.el.PropertyNotFoundException: Cannot find property value


入力データ取得機能(コレクタ)を使用しDBからデータを取得する際にDAOから例外が発生した場合の挙動を修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
DaoCollectorまたはDaoValidateCollectorを使用しDBからデータを取得する際にDAOから例外が発生した場合の挙動を修正しました。

なお、入力チェック機能を使用している場合に発生する入力チェックエラー例外(ValidationErrorException)は\
DAOからデータを取得した後に入力チェックを行い発生させているものであるため、本変更の影響をうけません。

影響を受けるメソッドは次の通りです。
 * DaoCollectorPrePostProcess#postprocessExceptionのメソッド引数に渡される例外
 * DaoCollector、DaoValidateCollectorのデータ取得メソッド\
   (next/getNext/getCurrent)からスローされる例外

.. tabularcolumns:: |p{0.35\linewidth}|p{0.25\linewidth}|p{0.25\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 40 50 15 
 
    * - 変更箇所
      - 3.5.0
      - 3.5.1
    * - DaoCollector、DaoValidateCollectorのデータ取得メソッドからスローされる例外
      - SystemException
         Caused by: InvocationTargetException
          Caused by: DataAccessException(※)
      - DataAccessException(※)
    * - postprocessExceptionの引数に渡される例外
      - InvocationTargetException
         Caused by: DataAccessException(※)
      - DataAccessException(※)

※DataAccessExceptionはDAOのメソッド実行中に発生する例外の共通の親クラスです。\
実際にスローされる例外はDataAccessExceptionのサブクラス(MyBatisSystemExceptionやBadSqlGrammarException等)です。

3.5.0から3.5.1への移行手順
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
      - 依存ライブラリの更新
      - **Required**
    * - 2.
      - Spring IO Platformバージョンのプロパティの追加
      - **Required**
    * - 3.
      - ValidationMessages.propertiesの差し替え
      - **Required**
    * - 4.
      - 入力データ取得機能(コレクタ)を使用してDBからデータを取得している部分の例外処理の見直し
      - **Required by case**

[Step 1] 依存ライブラリの更新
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
      - 3.5.0.RELEASE
      - **3.5.1.RELEASE**
      -
    * - Expression Language API (javax.el-api)
      - 2.2.5
      - \-
      - **削除**

**[手順の必要なケース]**

この対応は必須になります。

**[変更方法]**

プロジェクトのpom.xmlを更新します。\
<properties>セクションの<terasoluna-fw-batch.version>のプロパティ値を\
3.5.0.RELEASEから3.5.1.RELEASEに変更してください。

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.5.0.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.5.1.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

<dependencies>セクションからExpression Language API (javax.el-api)の依存定義を削除してください。

【変更前】

.. code-block:: xml

  <dependencies>
  <!-- omitted -->
      <dependency>
          <groupId>org.hibernate</groupId>
          <artifactId>hibernate-validator</artifactId>
      </dependency>
  <!-- ### Need to delete (from here) ### -->
      <dependency>
          <groupId>javax.el</groupId>
          <artifactId>javax.el-api</artifactId>
          <scope>runtime</scope>
      </dependency>
  <!-- ### Need to delete (to here) ### -->
      <dependency>
          <groupId>org.glassfish</groupId>
          <artifactId>javax.el</artifactId>
          <scope>runtime</scope>
      </dependency>
  <!-- omitted -->
  </dependencies>

【変更後】

.. code-block:: xml

  <dependencies>
  <!-- omitted -->
      <dependency>
          <groupId>org.hibernate</groupId>
          <artifactId>hibernate-validator</artifactId>
      </dependency>
      <dependency>
          <groupId>org.glassfish</groupId>
          <artifactId>javax.el</artifactId>
          <scope>runtime</scope>
      </dependency>
  <!-- omitted -->
  </dependencies>

**[参考]**

mavenコマンドを使用して配布物を再生成しない場合は、配布物の中にあるlibフォルダから「javax.el-api-2.2.5.jar」を削除してください。

 .. note:: **libフォルダについて**

  | ブランクプロジェクトのデフォルト実装では、mavenコマンドを使用して配布物を作成するとlibフォルダに依存ライブラリがコピーされ、実行時にはlibフォルダ配下の依存ライブラリが読み込まれるようになっています。


[Step 2] Spring IO Platformバージョンのプロパティの追加
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring IO Platformのバージョンについて、\
3.5.0では<dependency>タグの中に直接定義していましたが、\
3.5.1ではio.spring.platform.versionプロパティを定義し、プロパティ値を参照するように修正しました。

**[手順の必要なケース]**

この対応は必須になります。

**[変更方法]**

プロジェクトのpom.xmlを更新します。\
<properties>セクションに<io.spring.platform.version>プロパティを追加してください。\
Spring IO Platformのバージョンは、3.5.0同様、1.1.1.RELEASEを使用します。

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- == Spring IO Platform == -->
      <io.spring.platform.version>1.1.1.RELEASE</io.spring.platform.version>
  <!-- omitted -->
  </properties>

次に、<dependencyManagement>セクションのSpring IO Platform (platform-bom)の<version>タグで指定している\
値を新しく追加したプロパティに置き換えてください。

【変更前】

.. code-block:: xml

  <dependencyManagement>
      <dependencies>
      <!-- omitted -->
          <dependency>
              <groupId>io.spring.platform</groupId>
              <artifactId>platform-bom</artifactId>
              <version>1.1.1.RELEASE</version> <!-- ### Need to edit ### -->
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
      <!-- omitted -->
          <dependency>
              <groupId>io.spring.platform</groupId>
              <artifactId>platform-bom</artifactId>
              <version>${io.spring.platform.version}</version> <!-- ### Need to edit ### -->
              <type>pom</type>
              <scope>import</scope>
          </dependency>
      <!-- omitted -->
      </dependencies>
  </dependencyManagement>

[Step 3] ValidationMessages.propertiesの差し替え
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

この対応は必須になります。

**[変更方法]**

ValidationMessages.propertiesのメッセージを修正したため、\
プロジェクトのsrc/main/resources直下にあるValidationMessages.propertiesを差し替えてください。\
入力エラーメッセージの追加等を行っている場合は、変更をマージしてください。

変更されたメッセージは以下の4メッセージです。\
3.5.0では${value}(存在しないプロパティを参照)だった箇所を、3.5.1では${validateValue}(入力値が格納されたプロパティを参照)に修正しました。

【変更前】

.. code-block:: properties

  org.hibernate.validator.constraints.LuhnCheck.message               = The check digit for ${value} is invalid, Luhn Modulo 10 checksum failed
  org.hibernate.validator.constraints.Mod10Check.message              = The check digit for ${value} is invalid, Modulo 10 checksum failed
  org.hibernate.validator.constraints.Mod11Check.message              = The check digit for ${value} is invalid, Modulo 11 checksum failed
  org.hibernate.validator.constraints.ModCheck.message                = The check digit for ${value} is invalid, ${modType} checksum failed

【変更後】

.. code-block:: properties

  org.hibernate.validator.constraints.LuhnCheck.message               = The check digit for ${validatedValue} is invalid, Luhn Modulo 10 checksum failed
  org.hibernate.validator.constraints.Mod10Check.message              = The check digit for ${validatedValue} is invalid, Modulo 10 checksum failed
  org.hibernate.validator.constraints.Mod11Check.message              = The check digit for ${validatedValue} is invalid, Modulo 11 checksum failed
  org.hibernate.validator.constraints.ModCheck.message                = The check digit for ${validatedValue} is invalid, ${modType} checksum failed

[Step 4] 入力データ取得機能(コレクタ)を使用してDBからデータを取得している部分の例外処理の見直し
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

以下のケースと一致する場合、次の修正を行ってください。

  * 入力データ取得機能(コレクタ)を使用してDBからデータを取得している部分で例外処理を行っている場合

**[変更方法]**

DaoCollectorPrePostProcess#postprocessExceptionのメソッド引数に渡される例外、および、\
DaoCollector、DaoValidateCollectorのデータ取得メソッド(next/getNext/getCurrent)からスローされる例外が変更されたことに伴い、\
例外処理に影響がないか十分確認し、影響がある場合は適切に対応してください。
