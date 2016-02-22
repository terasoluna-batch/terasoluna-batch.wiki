3.5.2から3.6.0への移行について
================================================================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

3.6.0の概要
--------------------------------------------------------------------------------

本リリースは、特に以下のいずれかにあてはまるユーザーの皆様に、移行することを検討していただきたいと考えています。

* | BL-02 非同期型ジョブ実行機能を利用している。
  | 非同期実行時にマシンリソースを有効活用するための処理が追加されており、
  | 短時間に連続してジョブを起動するケースに対応している。
* | MyBatis3.2.xの問題が顕在化している、または、その可能性がある。
  | 特に重要なFixについては、以下を参照してください。
  | https://github.com/mybatis/mybatis-3/issues/224
* これからバッチアプリケーション開発が本格化する。

本リリースの主な変更点は以下となります。

* Spring IO Platformのバージョンを1.1.3.RELEASEから2.0.1.RELEASEへバージョンアップ
* MyBatisのバージョンを3.2.8から3.3.0へバージョンアップ
* ライブラリ依存関係の変更
* 内部構造の変更

Spring IO Platformのバージョンを1.1.3.RELEASEから2.0.1.RELEASEへバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring IO Platformのバージョンを1.1.3.RELEASEから2.0.1.RELEASEへバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。

.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - spring-aop
      - 4.1.7.RELEASE
      - 4.2.4.RELEASE
      -
    * - spring-beans
      - 4.1.7.RELEASE
      - 4.2.4.RELEASE
      -
    * - spring-context
      - 4.1.7.RELEASE
      - 4.2.4.RELEASE
      -
    * - spring-core
      - 4.1.7.RELEASE
      - 4.2.4.RELEASE
      -
    * - spring-expression
      - 4.1.7.RELEASE
      - 4.2.4.RELEASE
      -
    * - spring-jdbc
      - 4.1.7.RELEASE
      - 4.2.4.RELEASE
      -
    * - spring-tx
      - 4.1.7.RELEASE
      - 4.2.4.RELEASE
      -
    * - aspectjweaber
      - 1.8.6
      - 1.8.7
      -
    * - classmate
      - 1.0.0
      - 1.1.0
      -
    * - commons-collections
      - 3.2.1
      - 3.2.2
      -
    * - commons-dbcp2
      - 2.0.1
      - 2.1.1
      -
    * - commons-pool
      - 2.2
      - 2.4.2
      -
    * - hibernate-validator
      - 5.1.3.Final
      - 5.2.2.Final
      -
    * - jboss-logging
      - 3.1.3.GA
      - 3.3.0.Final
      -
    * - jcl-over-slf4j
      - 1.7.12
      - 1.7.13
      -
    * - slf4j-api
      - 1.7.12
      - 1.7.13
      -

MyBatisのバージョンを3.2.8から3.3.0へバージョンアップ
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
MyBatisのバージョンを3.2.8から3.3.0へバージョンアップしています。\
このバージョンアップに伴い、以下の依存ライブラリのバージョンが変更になります。

.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - mybatis
      - 3.2.8
      - 3.3.0
      -
    * - mybatis-spring
      - 1.2.2
      - 1.2.3
      -

ライブラリ依存関係の変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
フレームワークライブラリの依存関係が変更になります。

.. list-table::
    :header-rows: 1
    :widths: 20 30 30 20

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 変更内容
    * - args4j
      - N/A
      - 2.32
      - 新規追加
    * - dozer
      - N/A
      - 5.5.1
      - 新規追加
    * - dozer-spring
      - N/A
      - 5.5.1
      - 新規追加
    * - commons-logging
      - 1.2
      - N/A
      - 依存性削除(※1)
    * - terasoluna-validator
      - 3.5.2.RELEASE
      - N/A
      - 依存性削除(※1)

.. note:: **※1の依存性削除について**

  | terasoluna-commonsを単独使用、またはTERASOLUNA Server Framework for Java（Rich版）と併用している場合のみ影響します。

.. _inner-structure-change-label:

内部構造の変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
機能仕様への影響を局所化したうえで、内部構造を変更しています。
以下に変更箇所をクラス単位で列挙します。(パッケージは省略)
非推奨化・新規追加されたクラスの機能詳細は、APIドキュメントを参照してください。

.. list-table::
    :header-rows: 1
    :widths: 30 30 100

    * - クラス・インタフェース名
      - 変更内容
      - 変更理由
    * - JobUtil
      - 削除
      - JobControlFinder、JobStatusChangerへ移管したため。
    * - BatchServant
      - 削除
      - AsyncJobWorkerへ移管したため。
    * - BatchServantImpl
      - 削除
      - AsyncJobWorkerImplへ移管したため。
    * - BatchThreadPoolTaskExecutor
      - 削除
      - Spring FrameworkのThreadPoolTaskExecutorへ移管したため。
    * - RetryableExecuteException
      - 削除
      - 例外発生をトリガとしたリトライ処理をAdminConnectionRetryInterceptorへ移管したため。
    * - AbstractJobBatchExecutor
      - 削除
      - AsyncJobOperatorImpl、AsyncJobLauncherImplに移管したため。
    * - AbstractBatchExecutor
      - 削除
      - SyncJobOperatorImplに移管したため。
    * - BatchExecutor
      - 削除
      - 内部構造変更のため。
    * - AbstractBLogic
      - 削除
      - AbstractTransactionBLogicに移管したため。
    * - EventConstants
      - 削除
      - ステータスに応じた処理をJobControlFinder、JobStatusChangerに移管したため。
    * - JobComponent
      - 削除
      - @Componentを利用する方法に一本化したため。
    * - GenericBeanFactoryAccessorEx
      - 削除
      - @JobComponentアノテーション削除に伴い、本機能をSpring FrameworkのComponent scanに移管したため。
    * - BatchException
      - 一部メソッドの非推奨化
      - MessageUtilの非推奨化に合わせたため。
    * - MessageUtil
      - 非推奨化
      - MessageAccessorを利用する方法に一本化したため。
    * - DateUtil#getSystemTime()
      - 非推奨化
      - java.util.CalendarあるいはJoda-Timeのorg.joda.time.DateTime等で代替可能であるため。
    * - ThreadGroupApplicationContextHolder
      - 非推奨化
      - ApplicationContextをスレッドグループではなく、スレッド単位で持回るよう変更したため。
    * - AdminConnectionRetryInterceptor
      - 新規追加
      - 内部構造変更のため。
    * - ApplicationContextResolver
      - 新規追加
      - 内部構造変更のため。
    * - ApplicationContextResolverImpl
      - 新規追加
      - 内部構造変更のため。
    * - CacheableApplicationContextResolverImpl
      - 新規追加
      - 内部構造変更のため。
    * - AsyncJobWorker
      - 新規追加
      - 内部構造変更のため。
    * - AsyncJobWorkerImpl
      - 新規追加
      - 内部構造変更のため。
    * - BLogicResolver
      - 新規追加
      - 内部構造変更のため。
    * - BLogicResolverImpl
      - 新規追加
      - 内部構造変更のため。
    * - BLogicExecutor
      - 新規追加
      - 内部構造変更のため。
    * - BLogicExecutorImpl
      - 新規追加
      - 内部構造変更のため。
    * - JobControlFinder
      - 新規追加
      - 内部構造変更のため。
    * - JobControlFinderImpl
      - 新規追加
      - 内部構造変更のため。
    * - JobStatusChanger
      - 新規追加
      - 内部構造変更のため。
    * - JobStatusChangerImpl
      - 新規追加
      - 内部構造変更のため。
    * - AsyncBatchStopper
      - 新規追加
      - 内部構造変更のため。
    * - EndFileStopper
      - 新規追加
      - 内部構造変更のため。
    * - AsyncJobLauncher
      - 新規追加
      - 内部構造変更のため。
    * - AsyncJobLauncherImpl
      - 新規追加
      - 内部構造変更のため。
    * - JobOperator
      - 新規追加
      - 内部構造変更のため。
    * - SyncJobOperatorImpl
      - 新規追加
      - 内部構造変更のため。
    * - AsyncJobOperatorImpl
      - 新規追加
      - 内部構造変更のため。
    * - BLogicExceptionHandlerResolver
      - 新規追加
      - 内部構造変更のため。
    * - BLogicExceptionHandlerResolverImpl
      - 新規追加
      - 内部構造変更のため。
    * - BLogicParamConverter
      - 新規追加
      - 内部構造変更のため。
    * - BLogicParamConverterImpl
      - 新規追加
      - 内部構造変更のため。
    * - AsyncBatchExecutor
      - 内部実装変更
      - 本クラスから使用される機能群の内部構造変更のため。
    * - SyncBatchExecutor
      - 内部実装変更
      - 本クラスから使用される機能群の内部構造変更のため。

3.5.2から3.6.0への移行手順
--------------------------------------------------------------------------------

**[全般]**

移行手順は以下の通りになります。

 .. note:: **必要性の凡例**

    | **必須** : 3.5.2からの移行で対応が必須となる手順です。
    | **条件付き必須** : 特定の機能・設定が使用されている場合に限り、対応が必須となる手順です。
    | **推奨** : 対応しない場合であっても動作には影響を与えませんが、今後の保守の観点から対応すべき手順です。
    | **任意** : 対応しない場合であっても動作には影響を与えない、任意の手順です。


.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - 手順
      - 手続き
      - 必要性
    * - 1.
      - 依存ライブラリ定義(pom.xml)の更新
      - **必須**
    * - 2.
      - 管理用Bean定義ファイル(AdminContext.xml, AdminDataSource.xml)の更新
      - **必須**
    * - 3.
      - 管理用SQLマッピングファイル(SystemOracleDao.xml、SystemPostgreSQLDao.xml)の更新
      - **必須**
    * - 4.
      - ジョブBean定義ファイル(Bxxxxxx.xml)の更新
      - **条件付き必須**
    * - 5.
      - 共通コンテキストファイル(commonContext.xml)、データソース定義ファイル(dataSource.xml)の更新
      - **必須**
    * - 6.
      - プロパティファイル(batch.properties)の更新
      - **推奨**
    * - 7.
      - アプリケーション/Bean Validatorメッセージ定義ファイルの更新
      - **条件付き必須**
    * - 8.
      - Bean Validatorメッセージ定義ファイルの更新
      - **任意**
    * - 9.
      - 起動シェル・batファイルの更新
      - **条件付き必須**
    * - 10.
      - 削除クラスに依存した機能の移行
      - **条件付き必須**
    * - 11.
      - 非推奨化クラスに依存した機能の移行
      - **推奨**
    * - 12.
      - プロパティファイル（dozer.properties）の追加
      - **推奨**
    * - 13.
      - ResultHandler使用箇所の型パラメータ追加
      - **任意**

[Step 1] 依存ライブラリ定義(pom.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* TERASOLUNA Batch Framework for Java (3.6.0)の共通ライブラリと依存ライブラリを更新してください。

.. tabularcolumns:: |p{0.35\linewidth}|p{0.25\linewidth}|p{0.25\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 35 25 25 15

    * - ライブラリ名
      - 変更前のバージョン
      - 変更後のバージョン
      - 備考
    * - TERASOLUNA Batch Framework for Java (3.5.x) Library
      - 3.5.2.RELEASE
      - **3.6.0.RELEASE**
      -
    * - Spring IO Platform
      - 1.1.3.RELEASE
      - **2.0.1.RELEASE**
      -


**[手順の必要なケース]**

  * この対応は必須になります。

**[変更方法]**

  #. プロジェクトのpom.xmlを更新します。


#. **pom.xmlの更新**

* <properties>セクションの<terasoluna-fw-batch.version>のプロパティ値を\
  3.5.2.RELEASEから3.6.0.RELEASEに変更してください。

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.5.2.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>3.6.0.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

* <properties>セクションの<io.spring.platform.version>のプロパティ値を\
  1.1.3.RELEASEから2.0.1.RELEASEに変更してください。


【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>1.1.3.RELEASE</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更後】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <io.spring.platform.version>2.0.1.RELEASE</io.spring.platform.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

* <dependencies>セクションの<artifactId>terasoluna-batch</artifactId>の\
  <exclusions>ブロックを削除してください。

【変更前】

.. code-block:: xml

 <dependencies>
  <!-- omitted -->
  <!-- TERASOLUNA Batch Framework for Java -->
  <dependency>
    <groupId>jp.terasoluna.fw.batch</groupId>
    <artifactId>terasoluna-batch</artifactId>
    <exclusions>                                      <!-- ### Need to delete ### -->
      <exclusion>                                     <!-- ### Need to delete ### -->
        <groupId>jp.terasoluna.fw</groupId>           <!-- ### Need to delete ### -->
        <artifactId>terasoluna-validator</artifactId> <!-- ### Need to delete ### -->
      </exclusion>                                    <!-- ### Need to delete ### -->
      <exclusion>                                     <!-- ### Need to delete ### -->
         <groupId>commons-validator</groupId>         <!-- ### Need to delete ### -->
         <artifactId>commons-validator</artifactId>   <!-- ### Need to delete ### -->
      </exclusion>                                    <!-- ### Need to delete ### -->
      <exclusion>                                     <!-- ### Need to delete ### -->
         <groupId>commons-logging</groupId>           <!-- ### Need to delete ### -->
         <artifactId>commons-logging</artifactId>     <!-- ### Need to delete ### -->
      </exclusion>                                    <!-- ### Need to delete ### -->
    </exclusions>                                     <!-- ### Need to delete ### -->
  </dependency>
  <!-- omitted -->
 </dependencies>

【変更後】

.. code-block:: xml

 <dependencies>
  <!-- omitted -->
  <!-- TERASOLUNA Batch Framework for Java -->
  <dependency>
    <groupId>jp.terasoluna.fw.batch</groupId>
    <artifactId>terasoluna-batch</artifactId>
  </dependency>
  <!-- omitted -->
 </dependencies>

.. _step2-label:

[Step 2] 管理用Bean定義ファイル(AdminContext.xml, AdminDataSource.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* この対応は必須になります。

**[変更方法]**

* 管理用Bean定義ファイル(AdminContext.xml)を更新します。
* 管理用データソースBean定義ファイル(AdminDataSource.xml)を更新します。

**管理用Bean定義ファイル(AdminContext.xml)の更新**

* スキーマ定義にtask名前空間を追加します。
  (xmlns:taskと、xsi:schemaLocationの2か所ある点に注意)

【変更前】

.. code-block:: xml

  <beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:util="http://www.springframework.org/schema/util"
    xmlns:aop="http://www.springframework.org/schema/aop" xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="
  http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
  http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd
  http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd
  http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd"> <!-- ### Need to insert ### -->


【変更後】

.. code-block:: xml

  <beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:util="http://www.springframework.org/schema/util"
    xmlns:aop="http://www.springframework.org/schema/aop" xmlns:context="http://www.springframework.org/schema/context"
    xmlns:task="http://www.springframework.org/schema/task"
    xsi:schemaLocation="
  http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
  http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd
  http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd
  http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
  http://www.springframework.org/schema/task http://www.springframework.org/schema/task/spring-task.xsd">

* beans要素の一番上にアノテーション設定の定義を追加します。

【変更前】

.. code-block:: xml

  <beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:util="http://www.springframework.org/schema/util"
    xmlns:aop="http://www.springframework.org/schema/aop" xmlns:context="http://www.springframework.org/schema/context"
    xmlns:task="http://www.springframework.org/schema/task"
    xsi:schemaLocation="
      http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
      http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd
      http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd
      http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
      http://www.springframework.org/schema/task http://www.springframework.org/schema/task/spring-task.xsd">
  <!-- ### Need to insert ### -->


【変更後】

.. code-block:: xml

  <beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:util="http://www.springframework.org/schema/util"
    xmlns:aop="http://www.springframework.org/schema/aop" xmlns:context="http://www.springframework.org/schema/context"
    xmlns:task="http://www.springframework.org/schema/task"
    xsi:schemaLocation="
      http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
      http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd
      http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd
      http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
      http://www.springframework.org/schema/task http://www.springframework.org/schema/task/spring-task.xsd">
  <!-- アノテーションによる設定 -->
  <context:annotation-config />

* 3.5.2既存機能のうち、以下Bean定義を削除します。

  - messageSourceのbasenamesプロパティにある属性値のValidateMessages
  - ファイルDAOと関連定義
  - batchTaskExecutor
  - batchServant

【変更前】

.. code-block:: xml

  <!-- アノテーションによる設定 -->
  <context:annotation-config />

  <!-- omitted -->

  <!-- メッセージアクセサ -->
  <bean id="msgAcc" class="jp.terasoluna.fw.batch.message.MessageAccessorImpl" />
  <!-- メッセージプロパティファイル設定 -->
  <bean id="messageSource"
      class="org.springframework.context.support.ResourceBundleMessageSource">
      <property name="basenames"
          value="ValidationMessages, application-messages" /> <!-- ### Need to edit ### -->
  </bean>

  <!-- ### ↓↓↓ Need to delete ↓↓↓ ### -->
  <!-- ファイル操作ユーティリティ -->
  <bean id="fileControl" class="jp.terasoluna.fw.file.util.FileControlImpl">
      <!-- 生成されたファイルは常に上書きする。 -->
      <property name="checkFileExist" value="true" />
  </bean>
  
  <!-- CSVファイルアクセス用（入力）DAO -->
  <bean id="csvFileQueryDAO" class="jp.terasoluna.fw.file.dao.standard.CSVFileQueryDAO"
      parent="fileQueryDAO" />
  
  <!-- 固定長ファイルアクセス用（入力）DAO -->
  <bean id="fixedFileQueryDAO" class="jp.terasoluna.fw.file.dao.standard.FixedFileQueryDAO"
      parent="fileQueryDAO" />
  
  <!-- 可変長ファイルアクセス用（入力）DAO -->
  <bean id="variableFileQueryDAO"
      class="jp.terasoluna.fw.file.dao.standard.VariableFileQueryDAO"
      parent="fileQueryDAO" />
  
  <!-- その他ファイルアクセス用（入力）DAO -->
  <bean id="plainFileQueryDAO" class="jp.terasoluna.fw.file.dao.standard.PlainFileQueryDAO"
      parent="fileQueryDAO" />
  
  <!-- ファイルアクセス用（入力）DAO 共通定義 -->
  <bean id="fileQueryDAO"
      class="jp.terasoluna.fw.file.dao.standard.AbstractFileQueryDAO"
      abstract="true">
      <property name="columnParserMap" ref="columnParserMap" />
  </bean>
  
  <!-- CSVファイルアクセス用（出力）DAO -->
  <bean id="csvFileUpdateDAO" class="jp.terasoluna.fw.file.dao.standard.CSVFileUpdateDAO"
      parent="fileUpdateDAO" />
  
  <!-- 固定長ファイルアクセス用（出力）DAO -->
  <bean id="fixedFileUpdateDAO"
      class="jp.terasoluna.fw.file.dao.standard.FixedFileUpdateDAO"
      parent="fileUpdateDAO" />
  
  <!-- 可変長ファイルアクセス用（出力）DAO -->
  <bean id="variableFileUpdateDAO"
      class="jp.terasoluna.fw.file.dao.standard.VariableFileUpdateDAO"
      parent="fileUpdateDAO" />
  
  <!-- その他ファイルアクセス用（出力）DAO -->
  <bean id="plainFileUpdateDAO"
      class="jp.terasoluna.fw.file.dao.standard.PlainFileUpdateDAO"
      parent="fileUpdateDAO" />
  
  <!-- ファイルアクセス用（出力）DAO 共通定義 -->
  <bean id="fileUpdateDAO"
      class="jp.terasoluna.fw.file.dao.standard.AbstractFileUpdateDAO"
      abstract="true" scope="prototype">
      <property name="columnFormatterMap" ref="columnFormatterMap" />
  </bean>
  
  <!-- ファイルアクセス用（入力）パーサーMap -->
  <util:map id="columnParserMap">
      <entry key="java.lang.String">
          <bean class="jp.terasoluna.fw.file.dao.standard.NullColumnParser" />
      </entry>
      <entry key="java.util.Date">
          <bean class="jp.terasoluna.fw.file.dao.standard.DateColumnParser" />
      </entry>
      <entry key="java.math.BigDecimal">
          <bean
              class="jp.terasoluna.fw.file.dao.standard.DecimalColumnParser" />
      </entry>
      <entry key="int">
          <bean class="jp.terasoluna.fw.file.dao.standard.IntColumnParser" />
      </entry>
  </util:map>
  
  <!-- ファイルアクセス用（出力）フォーマッターMap -->
  <util:map id="columnFormatterMap">
      <entry key="java.lang.String">
          <bean
              class="jp.terasoluna.fw.file.dao.standard.NullColumnFormatter" />
      </entry>
      <entry key="java.util.Date">
          <bean
              class="jp.terasoluna.fw.file.dao.standard.DateColumnFormatter" />
      </entry>
      <entry key="java.math.BigDecimal">
          <bean
              class="jp.terasoluna.fw.file.dao.standard.DecimalColumnFormatter" />
      </entry>
      <entry key="int">
          <bean
              class="jp.terasoluna.fw.file.dao.standard.IntColumnFormatter" />
      </entry>
  </util:map>
  
  <!-- バッチ実行用スレッドプールタスクエグゼキュータ -->
  <bean id="batchTaskExecutor"
      class="jp.terasoluna.fw.batch.executor.concurrent.BatchThreadPoolTaskExecutor">
      <property name="corePoolSize" value="1" />
      <property name="maxPoolSize" value="2" />
  </bean>
  
  <!-- スレッド実行用Runnableクラス（scopeは必ずprototypeにすること） --> 
  <bean id="batchServant" scope="prototype"
      class="jp.terasoluna.fw.batch.executor.concurrent.BatchServantImpl">
  </bean>
  <!-- ### ↑↑↑ Need to delete ↑↑↑ ### -->


【変更後】

.. code-block:: xml

  <!-- アノテーションによる設定 -->
  <context:annotation-config />

  <!-- omitted -->

  <!-- メッセージアクセサ -->
  <bean id="msgAcc" class="jp.terasoluna.fw.batch.message.MessageAccessorImpl" />
  <!-- メッセージプロパティファイル設定 -->
  <bean id="messageSource"
      class="org.springframework.context.support.ResourceBundleMessageSource">
      <property name="basenames"
          value="application-messages" />
  </bean>


* 3.6.0新規機能の以下Bean定義を追加します。

  #. batch.propertiesによるプロパティ値置換定義(property-placeholder)
  #. MessageUtil
  #. blogicExceptionHandlerResolver
  #. blogicApplicationContextResolver
  #. blogicResolver
  #. blogicExecutor
  #. blogicParamConverter
  #. syncJobOperator
  #. asyncJobWorker
  #. batchTaskExecutor
  #. asyncJobLauncher
  #. asyncBatchStopper
  #. asyncJobOperator

【変更前】

.. code-block:: xml

  <!-- アノテーションによる設定 -->
  <context:annotation-config />
  
  <!-- omitted -->
  
  <!-- メッセージアクセサ -->
  <bean id="msgAcc" class="jp.terasoluna.fw.batch.message.MessageAccessorImpl" />
  <!-- メッセージプロパティファイル設定 -->
  <bean id="messageSource"
        class="org.springframework.context.support.ResourceBundleMessageSource">
        <property name="basenames"
            value="application-messages" />
  </bean>
  
  <!-- ### Need to insert ### -->


【変更後】

.. code-block:: xml

  <!-- アノテーションによる設定 -->
  <context:annotation-config />

  <!-- omitted -->

  <!-- メッセージアクセサ -->
  <bean id="msgAcc" class="jp.terasoluna.fw.batch.message.MessageAccessorImpl" />
  <!-- メッセージプロパティファイル設定 -->
  <bean id="messageSource"
        class="org.springframework.context.support.ResourceBundleMessageSource">
        <property name="basenames"
            value="application-messages" />
  </bean>

  <context:property-placeholder location="appprops/batch.properties" order="1" ignore-unresolvable="true" />

  <bean class="jp.terasoluna.fw.batch.util.MessageUtil">
      <property name="messageAccessor" ref="msgAcc" />
  </bean>
  
  <!-- ジョブ個別例外ハンドラの解決クラス -->
  <bean id="blogicExceptionHandlerResolver"
        class="jp.terasoluna.fw.batch.exception.handler.BLogicExceptionHandlerResolverImpl" />
  
  <!-- ジョブBean定義ファイルの解決クラス -->
  <bean id="blogicApplicationContextResolver"
      class="jp.terasoluna.fw.batch.executor.ApplicationContextResolverImpl">
      <property name="commonContextClassPath"
          value="classpath:beansDef/commonContext.xml, classpath:beansDef/dataSource.xml" />
  </bean>
  
  <!-- ビジネスロジックの解決クラス -->
  <bean id="blogicResolver" class="jp.terasoluna.fw.batch.blogic.BLogicResolverImpl" />
  
  <!-- ビジネスロジックの実行クラス -->
  <bean id="blogicExecutor" class="jp.terasoluna.fw.batch.executor.BLogicExecutorImpl" />
  
  <!-- ジョブ起動引数をビジネスロジックの入力パラメータに変換するクラス -->
  <bean id="blogicParamConverter" class="jp.terasoluna.fw.batch.blogic.vo.BLogicParamConverterImpl">
    <constructor-arg index="0">
      <!-- マッパ― -->
      <bean id="blogicParamMapper" class="org.dozer.spring.DozerBeanMapperFactoryBean" />
    </constructor-arg>
  </bean>
  
  <!-- 同期型ジョブの操作クラス -->
  <bean id="syncJobOperator"
      class="jp.terasoluna.fw.batch.executor.controller.SyncJobOperatorImpl">
    <constructor-arg index="0" ref="blogicApplicationContextResolver" />
    <constructor-arg index="1" ref="blogicParamConverter" />
    <constructor-arg index="2" ref="blogicExceptionHandlerResolver" />
    <constructor-arg index="3" ref="blogicResolver" />
    <constructor-arg index="4" ref="blogicExecutor" />
  </bean>
  
  <!-- 非同期型ジョブ実行クラス -->
  <bean id="asyncJobWorker"
      class="jp.terasoluna.fw.batch.executor.AsyncJobWorkerImpl">
    <constructor-arg index="0" ref="blogicResolver" />
    <constructor-arg index="1" ref="blogicExceptionHandlerResolver" />
    <constructor-arg index="2" ref="blogicApplicationContextResolver" />
    <constructor-arg index="3" ref="jobControlFinder" />
    <constructor-arg index="4" ref="blogicParamConverter" />
    <constructor-arg index="5" ref="blogicExecutor" />
    <constructor-arg index="6" ref="jobStatusChanger" />
  </bean>
  
  <!-- 非同期型ジョブ実行用スレッドプールタスクエグゼキュータ -->
  <task:executor id="batchTaskExecutor" pool-size="10-10" queue-capacity="10" />
  
  <!-- 非同期型ジョブの起動クラス -->
  <bean id="asyncJobLauncher"
      class="jp.terasoluna.fw.batch.executor.controller.AsyncJobLauncherImpl">
    <constructor-arg index="0" ref="batchTaskExecutor" />
    <constructor-arg index="1" ref="asyncJobWorker" />
  </bean>
  
  <!-- 非同期型ジョブ実行機能の停止クラス -->
  <bean id="asyncBatchStopper" class="jp.terasoluna.fw.batch.executor.controller.EndFileStopper" />
  
  <!-- 非同期型ジョブの操作クラス -->
  <bean id="asyncJobOperator"
      class="jp.terasoluna.fw.batch.executor.controller.AsyncJobOperatorImpl">
    <constructor-arg index="0" ref="jobControlFinder" />
    <constructor-arg index="1" ref="asyncJobLauncher" />
    <constructor-arg index="2" ref="asyncBatchStopper" />
  </bean>

.. note:: **共通コンテキストの一元化について**

  | バージョン3.5.2まで、共通コンテキストファイル(commonContext.xml)、データソース定義ファイル(dataSource.xml)は
  | ジョブ実行単位で毎回ApplicationContextインスタンスを生成し動作していましたが、
  | 3.6.0からBlogicApplicationContextResolverにより、一度だけ生成し各ジョブ間で共有できるようになりました。
  | これらのファイル内でユーザー独自の共通機能が定義されており、ジョブの実行単位間で併用できない設計の場合はcommonContextClassPathのプロパティ要素を削除してください。
  | 詳細は「TERASOLUNA Batch Framework for Java ver3.x本体説明書」の『BL-02 非同期型ジョブ実行機能』を参照してください。

.. note:: **batchTaskExecutorの設定変更について**

  | batchTaskExecutorの定義名は3.5.2から変更がありませんが、使用するクラス(ThreadPoolTaskExecutor)が変更となります。
  | 現在使用しているcorePoolSize,maxPoolSizeの値に基づき、pool-sizeとqueue-capacityの再設定が必要です。
  | これら設定値の詳細は「TERASOLUNA Batch Framework for Java ver3.x本体説明書」の『BL-02 非同期型ジョブ実行機能』を参照してください。

**管理用データソースBean定義ファイル定義(AdminDataSource.xml)の更新**

* 3.6.0新規機能の記述を追加します。

【変更前】

.. code-block:: xml

  <!-- DBCPのデータソースを設定する。 -->
  <context:property-placeholder location="mybatisAdmin/jdbc.properties" /> <!-- ### Need to edit ### -->
  <!-- ommitted -->
  <!-- システム利用DAO定義(PostgreSQL) -->
  <bean id="systemDao" class="org.mybatis.spring.mapper.MapperFactoryBean">
    <property name="mapperInterface"
            value="jp.terasoluna.fw.batch.executor.dao.SystemPostgreSQLDao" />
    <property name="sqlSessionFactory" ref="sysSqlSessionFactory" />
  </bean>
  
  <!-- ### Need to insert ### -->

【変更後】

.. code-block:: xml

  <!-- DBCPのデータソースを設定する。 -->
  <context:property-placeholder location="mybatisAdmin/jdbc.properties" order="2" ignore-unresolvable="true" />
  <!-- ommitted -->
  <!-- システム利用DAO定義(PostgreSQL) -->
  <bean id="systemDao" class="org.mybatis.spring.mapper.MapperFactoryBean">
    <property name="mapperInterface"
            value="jp.terasoluna.fw.batch.executor.dao.SystemPostgreSQLDao" />
    <property name="sqlSessionFactory" ref="sysSqlSessionFactory" />
  </bean>
  
  <!-- ジョブのパラメータ検索クラス -->
  <bean id="jobControlFinder" class="jp.terasoluna.fw.batch.executor.repository.JobControlFinderImpl">
    <constructor-arg index="0" ref="systemDao" />
  </bean>
  
  <!-- ジョブの実行ステータス更新クラス -->
  <bean id="jobStatusChanger" class="jp.terasoluna.fw.batch.executor.repository.JobStatusChangerImpl">
    <constructor-arg index="0" ref="systemDao" />
    <constructor-arg index="1" ref="adminTransactionManager" />
  </bean>
  
  <!-- データベース異常時のリトライ機能(非同期型ジョブ実行機能用) AOP定義
  <bean id="adminConnectionRetryInterceptor"
    class="jp.terasoluna.fw.batch.executor.AdminConnectionRetryInterceptor" />
  <aop:config>
    <aop:pointcut id="adminConnectionRetryPointcut"
            expression=" execution(* jp.terasoluna.fw.batch.executor.repository.JobStatusChanger.*(..))
                       || execution(* jp.terasoluna.fw.batch.executor.repository.JobControlFinder.*(..))" />
    <aop:advisor advice-ref="adminConnectionRetryInterceptor" pointcut-ref="adminConnectionRetryPointcut" />
  </aop:config>
  -->

.. note:: **DBリトライ機能の有効化（XMLのコメントイン）について**

  | DB接続リトライを使用している場合はadminConnectionRetryInterceptor定義をコメントインする必要があります。
  | batch.propertiesでbatchTaskExecutor.dbAbnormalRetryMaxに1以上の値が設定されているとき、DB接続リトライを使用していると判定することができます。
  | DB接続リトライの機能詳細は「TERASOLUNA Batch Framework for Java ver3.x本体説明書」の『BL-02 非同期型ジョブ実行機能』を参照してください。


[Step 3] 管理用SQLマッピングファイル(SystemOracleDao.xml、SystemPostgreSQLDao.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* この対応は必須になります。

**[変更方法]**

* SystemOracleDao.xml、SystemPostgreSQLDao.xmlを更新します。

  * id="selectJobList"であるselect要素からwhere句のifブロックを削除します。
  * id="updateJobTable"であるupdate要素の#{updDateTime}を **SystemOracleDao.xmlはCURRENT_TIMESTAMP、SystemPostgreSQLDao.xmlはSTATEMENT_TIMESTAMP()** に置換します。
 
 (以下はSystemPostgreSQLDao.xmlの例です。)

【変更前】

.. code-block:: xml

  <!-- ジョブリスト取得 -->
  <select id="selectJobList" parameterType="BatchJobListParam"
      resultType="BatchJobListResult">
      SELECT
          A.JOB_SEQ_ID AS jobSequenceId
      FROM
          JOB_CONTROL A
      <where>
          <if test="jobAppCd != null">    <!-- ### Need to delete ### -->
              A.JOB_APP_CD = #{jobAppCd}  <!-- ### Need to delete ### -->
          </if>                           <!-- ### Need to delete ### -->
          <if
              test="curAppStatusList != null and curAppStatusList.size() != 0">
              <foreach item="curAppStatus" collection="curAppStatusList"
                  open="AND (" close=")" separator=" OR ">
                  A.CUR_APP_STATUS = #{curAppStatus}
              </foreach>
          </if>
      </where>
      <!-- omitted -->
  </select>
  <!-- omitted -->
  <!-- ジョブ更新 -->
  <update id="updateJobTable" parameterType="BatchJobManagementUpdateParam">
      UPDATE
      JOB_CONTROL
      <set> <!-- ### Need to edit ### -->
          UPD_DATE_TIME = #{updDateTime},
          <if test="blogicAppStatus != null and blogicAppStatus != ''">
              BLOGIC_APP_STATUS = #{blogicAppStatus},
          </if>
          <if test="curAppStatus != null and curAppStatus != ''">
              CUR_APP_STATUS = #{curAppStatus}
          </if>
      </set>
      WHERE
      JOB_SEQ_ID = #{jobSequenceId}
  </update>


【変更後】

.. code-block:: xml

  <!-- ジョブリスト取得 -->
  <select id="selectJobList" parameterType="BatchJobListParam"
      resultType="BatchJobListResult">
      SELECT
          A.JOB_SEQ_ID AS jobSequenceId
      FROM
          JOB_CONTROL A
      <where>
          <if
              test="curAppStatusList != null and curAppStatusList.size() != 0">
              <foreach item="curAppStatus" collection="curAppStatusList"
                  open="AND (" close=")" separator=" OR ">
                  A.CUR_APP_STATUS = #{curAppStatus}
              </foreach>
          </if>
      </where>
      <!-- omitted -->
  </select>
  <!-- omitted -->
  <!-- ジョブ更新 -->
  <update id="updateJobTable" parameterType="BatchJobManagementUpdateParam">
      UPDATE
      JOB_CONTROL
      <set>
          UPD_DATE_TIME = STATEMENT_TIMESTAMP(),
          <if test="blogicAppStatus != null and blogicAppStatus != ''">
              BLOGIC_APP_STATUS = #{blogicAppStatus},
          </if>
          <if test="curAppStatus != null and curAppStatus != ''">
              CUR_APP_STATUS = #{curAppStatus}
          </if>
      </set>
      WHERE
      JOB_SEQ_ID = #{jobSequenceId}
  </update>


[Step 4] ジョブBean定義ファイル(Bxxxxxx.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* この対応は「:ref:`step2-label`」で管理用Bean定義ファイル（ApplicationContext.xml）のblogicApplicationContextResolverで\
  commonContextClassPathプロパティに共通コンテキスト（commonContext.xml）およびデータソース定義(dataSource.xml)\
  を設定した場合はジョブBean定義ファイルから、これらのインポート対象を削除します。

**[変更方法]**

* import要素によるインポート対象としているcommonContext.xml、dataSource.xmlの2つを削除します。

【変更前】

.. code-block:: xml

  <!-- 共通コンテキスト(フレームワークの共通機能を使う場合、かならずインポートすること。)  --> <!-- ### Need to delete ### -->
  <import  resource="classpath:beansDef/commonContext.xml" /> <!-- ### Need to delete ### -->
  
  <!-- データソース設定  -->                                  <!-- ### Need to delete ### -->
  <import  resource="classpath:beansDef/dataSource.xml" />    <!-- ### Need to delete ### -->

【変更後】

.. code-block:: xml

  <!-- no definition -->

[Step 5] 共通コンテキストファイル(commonContext.xml)、データソース定義ファイル(dataSource.xml)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* この対応は必須になります。

**[変更方法]**

* messageSource定義のbasenamesプロパティからValidationMessagesを除外し、beanValidator定義のvalidationMessageSourceプロパティを削除します。

  * 3.6.0より、messageSourceで使用される以下2つのプロパティファイルの役割を明確に分離したため、定義変更が必要となります。

    * ValidationMessages.propertiesはBean Validatorによる入力チェックエラーメッセージを定義します。
    * application-messagesはビジネスロジック内で出力されるメッセージを定義します。

* データソース定義ファイル(dataSource.xml)を更新します。

**messageSource定義のbasenamesプロパティからValidationMessagesを除外し、beanValidator定義のvalidationMessageSourceプロパティを削除します。**

【変更前】

.. code-block:: xml

  <!-- メッセージプロパティファイル設定 -->
  <bean id="messageSource"
      class="org.springframework.context.support.ResourceBundleMessageSource">
    <property name="basenames"
      value="ValidationMessages, application-messages" />          <!-- ## Need to edit ## -->
  </bean>
  <!-- omitted -->
  <!-- 入力チェック用Validator -->
  <bean id="beanValidator"
      class="org.springframework.validation.beanvalidation.LocalValidatorFactoryBean">
    <property name="validationMessageSource" ref="messageSource"/> <!-- ## Need to delete ## -->
  </bean>

【変更後】

.. code-block:: xml

  <!-- メッセージプロパティファイル設定 -->
  <bean id="messageSource"
      class="org.springframework.context.support.ResourceBundleMessageSource">
    <property name="basenames"
      value="application-messages" />          <!-- ## Need to edit ## -->
  </bean>
  <!-- omitted -->
  <!-- 入力チェック用Validator -->
  <bean id="beanValidator"
      class="org.springframework.validation.beanvalidation.LocalValidatorFactoryBean">
  </bean>

**データソース定義ファイル(dataSource.xml)を更新します。**

データソース定義ファイル(dataSource.xml)の変更内容は実行環境に依存するため、省略します。
詳細については以下注釈を参照してください。

.. note:: **共通コンテキスト一元化に伴うDB接続プール設定の考慮について**

  | 以前のバージョンでは、データソース定義ファイル(dataSource.xml)で設定されるDB接続プールの設定は個々のジョブに対する値でした。
  | 「:ref:`step2-label`」でデータソース定義ファイル(dataSource.xml)によるApplicationContextがバッチアプリケーション全体で共用されるようになった結果、多重実行されるジョブ間においてDB接続プールが共用されます。
  | このため、DB接続プールの設定が「最大多重のジョブ実行時に耐えうる値」として十分であるかご確認ください。


[Step 6] プロパティファイル(batch.properties)の更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* バッチアプリケーション上の動作には影響がありませんが、3.6.0から不要となる設定のため\
  当該のプロパティを削除することを推奨します。

**[変更方法]**

* 設定不要となった以下プロパティについて削除を行います。

【変更前】

.. code-block:: jproperties

  # omitted
  messageAccessor.default=msgAcc
  # omitted
  systemDataSource.systemDao=systemDao
  systemDataSource.transactionManager=adminTransactionManager
  batchTaskExecutor.default=batchTaskExecutor
  batchTaskExecutor.batchServant=batchServant

【変更後】

.. code-block:: jproperties

  # no definition

[Step 7] アプリケーション/Bean Validatorメッセージ定義ファイルの更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* Bean Validatorによる独自の入力チェックエラーメッセージの定義をアプリケーションメッセージ定義ファイル(application-messages.properties)に
  記載している場合、Bean Validatorメッセージ定義ファイル(ValidationMessages.properties)へ記述内容を移動します。
  既に入力チェックエラーメッセージの定義がBean Validatorメッセージ定義ファイルにのみ記述されている場合、
  あるいは独自メッセージ定義を使用していない場合はこの対応は不要です。

**[変更方法]**

* アプリケーションメッセージ定義ファイル(application-messages.properties)から、\
  Bean Validatorメッセージ定義ファイル(ValidationMessages.properties)へ
  入力チェックエラーメッセージを移動します。

【変更前】

application-messages.properties

.. code-block:: jproperties

  xxx.xxx.AssertSpecial.message = special assert message

ValidationMessages.properties

.. code-block:: jproperties

  # no definition

【変更後】

application-messages.properties

.. code-block:: jproperties

  # no definition

ValidationMessages.properties

.. code-block:: jproperties

  xxx.xxx.AssertSpecial.message = special assert message

[Step 8] Bean Validatorメッセージ定義ファイルの更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* この対応は任意です。

**[変更方法]**

* Bean Validatorメッセージ定義ファイル(ValidationMessages.properties)の
  メッセージキーで、以下のパッケージ名から始まるものをコメントアウトします。

  * javax.validation.constraints
  * org.hibernate.validator.constraints

【変更前】

.. code-block:: jproperties

  javax.validation.constraints.AssertFalse.message = must be false
  javax.validation.constraints.AssertTrue.message  = must be true
  # omitted
  org.hibernate.validator.constraints.CreditCardNumber.message        = invalid credit card number
  org.hibernate.validator.constraints.EAN.message                   = invalid {type} barcode
  # omitted

【変更後】

.. code-block:: jproperties

  # javax.validation.constraints.AssertFalse.message = must be false
  # javax.validation.constraints.AssertTrue.message  = must be true
  # omitted
  # org.hibernate.validator.constraints.CreditCardNumber.message        = invalid credit card number
  # org.hibernate.validator.constraints.EAN.message                   = invalid {type} barcode
  # omitted


[Step 9] 起動シェル・batファイルの更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* この対応は起動シェル・batファイルで、同期・非同期ジョブ実行機能終了時に\
  **フレームワークからの異常終了ステータスを-1で返却されることを前提とした** 判定
  がある場合に対応が必須となります。

**[変更方法]**

* バージョン3.5.2までフレームワーク内部動作で異常終了を検知した場合、プロセスリターンコードとして-1、または255を返却していましたが、\
  OS・処理系によってはリターンコードとして負数が扱えないため、255に一本化しています。
  このため、 **-1を含む範囲で判定が行われている箇所は255が返却される想定として書き換える** 必要があります。
  なお、正常終了のみをホワイトリスト化しており、正常終了値に255を含んでいない場合、対応は不要です。

  以下はbatファイルによる起動スクリプトの記述例です。

【変更前】


.. code-block:: bat

  java jp.terasoluna.fw.batch.executor.SyncBatchExecutor B000001
  IF %ERRORLEVEL% EQU 0  GOTO lbl_OnNormal
  IF %ERRORLEVEL% EQU -1 GOTO lbl_OnError
  REM omitted.

【変更後】

.. code-block:: bat

  java jp.terasoluna.fw.batch.executor.SyncBatchExecutor B000001
  IF %ERRORLEVEL% EQU 0   GOTO lbl_OnNormal
  IF %ERRORLEVEL% EQU 255 GOTO lbl_OnError
  REM omitted.


[Step 10] 削除クラスに依存した機能の移行
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* この対応は3.6.0で **削除** となった\「:ref:`inner-structure-change-label`」の
  クラス・インタフェースを使用している場合に必須となります。

**[変更方法]**

* 以下のクラスは拡張ポイントやビジネスロジック内部での使用を目的とした機能であったため、個別に説明します。

  * JobComponent
  * BatchServant

**JobComponent**

ビジネスロジッククラスに付与される@JobComponentアノテーションは@Componentによって代替します。
**ビジネスロジッククラスが「ジョブ業務コード＋"BLogic"」という命名では\
ない場合、@Componentに付与されるBean名称として\
「ジョブ業務コード＋"BLogic"」** に置き換える必要があります。

【変更前】

.. code-block:: java

  @JobComponent(jobId = " B000001")
  public class SampleBLogic implements BLogic {
    // omitted
  }

【変更後】

.. code-block:: java

  @Component("B000001BLogic")
  public class SampleBLogic implements BLogic {
    // omitted
  }

**BatchServant**

非同期バッチ実行機能のワーカスレッドの内部処理としてBatchServant(Impl)の拡張実装が行われている場合、\
AsyncJobWorker(Impl)にBatchServantの拡張内容を移植したクラスを作成します。
管理用Bean定義ファイル(AdminContext.xml)への反映の上、十分な動作検証を行ってください。

(BatchServantの拡張内容により実装が大きく異なるため、変更例は省略します。)

[Step 11] 非推奨化クラスに依存した機能の移行
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

* この対応は3.6.0で **非推奨化** となった「:ref:`inner-structure-change-label`」の\
  クラス・インタフェースを使用している場合に必須となります。

**[変更方法]**

* 非推奨化機能のうち以下3つはビジネスロジック内部で使用される可能性があるため、
  代替方法について個別に説明します。

  * MessageUtil
  * ThreadGroupApplicationContextHolder
  * BatchException

**MessageUtil**

3.6.0で非推奨となったMessageUtilはMessageAccessorによって代替します。
ビジネスロジック中でMessageUtilを使用している場合、以下の要領で\
MessageAccessorに置き換えてください。

【変更前】

.. code-block:: java

  public class B000001BLogic implements BLogic {

    public int execute(BLogicParam param) {
      String message = MessageUtil.getMessage("aaaa.bbbb.message",new String[]{"str1", "str2"});
      // omitted.
      return 0;
    }
  }

【変更後】

.. code-block:: java

  public class B000001BLogic implements BLogic {
  
    @Inject
    MessageAccessor msgAcc;

    public int execute(BLogicParam param) {
      String message = msgAcc.getMessage("aaaa.bbbb.message",new String[]{"str1", "str2"});
      // omitted.
      return 0;
    }
  }

.. warning:: **MessageUtilとMessageAccessorの挙動の違いについて**

  引数で与えられたキーを元に\messageSourceからメッセージ本文が引き当てられなかった場合、それぞれ以下の\
  動作となる点に注意してください。

  * MessageUtil: "Message not found. CODE:[メッセージキー]" というメッセージが返却される。
  * MessageAccessor: NoSuchMessageExceptionがスローされる。

**ThreadGroupApplicationContextHolder**

ビジネスロジック内で本クラスを使用している場合は、\
ApplicationContextAware#setApplicationContext()を実装することにより
ApplicationContextをインジェクションすることが可能であるため、
この方法を代替とします。

【変更前】

.. code-block:: java

  public class B000001BLogic implements BLogic {
    public int execute(BLogicParam param) {
      ApplicationContext ctx = ThreadGroupApplicationContextHolder.getCurrentThreadGroupApplicationContext();
      // omitted.
      return 0;
    }
  }

【変更後】

.. code-block:: java

  public class B000001BLogic implements BLogic, ApplicationContextAware {

    ApplicationContext applicationContext;

    @Override
    public void setApplicationContext(ApplicationContext applicationContext)
            throws BeansException {
        this.applicationContext = applicationContext;
    }

    public int execute(BLogicParam param) {
      // omitted.
      return 0;
    }
  }

.. note:: **ThreadGroupApplicationContextHolder使用上の考慮点**

  3.6.0からThreadGroupApplicationContextHolderは\
  ビジネスロジックと同一スレッド内でのみ、ジョブ実行時の\
  ApplicationContextを取得することができます。

  ビジネスロジックとは異なるスレッドで動作する箇所において\
  ThreadGroupApplicationContextHolderを使用している場合は別途修正が\
  必要となります。

**BatchException**

本クラスが提供するメソッドのうちmessageIdを引数に取るメソッドは非推奨となりました。
BatchExceptionインスタンスを生成する前にメッセージを解決することで代替するよう変更してください。

【変更前】

.. code-block:: java

  public class B000001BLogic implements BLogic {
    public int execute(BLogicParam param) {
      // omitted.
      throw BatchException.createException("message.key1", params);
    }
  }

【変更後】

.. code-block:: java

  public class B000001BLogic implements BLogic {

    @Inject
    MessageAccessor messageAccessor;

    public int execute(BLogicParam param) {
      // omitted.
      String msg = messageAccessor.getMessage("message.key1", params);
      throw new BatchException("message.key1", msg);
    }
  }

[Step 12] プロパティファイル（dozer.properties）の追加
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**[手順の必要なケース]**

  * この対応は推奨手順です。
  * 対応を行わない場合アプリケーションの動作には影響を与えませんが、起動時に\
    警告ログが出力されます。

.. code-block:: none

  [2016/02/16 18:11:24] [main] [o.d.c.GlobalSettings  ] [WARN ] Dozer configuration file not found: dozer.properties.  Using defaults for all Dozer global properties.

**[変更方法]**

  #. プロジェクトのルートフォルダ/src/main/resources/配下にdozer.properties（空ファイル）を追加します。
     (変更方法は簡易であるため、対応前後の例は省略します。)

[Step 13] ResultHandler使用箇所の型パラメータ追加
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**[手順の必要なケース]**

  * この対応は任意手順です。
  * 本バージョンから使用されるMyBatis3.3.0では、DB参照結果を取得する\
    インタフェースであるResultHandler宣言で総称型（Generic type）を指定するようになりました。
    http://www.mybatis.org/mybatis-3/ja/java-api.html
  * この対応を行わない場合、アプリケーションの動作には影響がありませんが、\
    ビルド環境下によってはコンパイル時に警告(Class is a raw type.～)が\
    報告される原因となります。

**[変更方法]**

  #. Daoインタフェースを対象にResultHandlerの使用箇所をgrepコマンド等で抽出します。
     (実施例は省略します。)
  #. ResultHandlerの使用箇所にDB参照結果のDTOを型パラメータとして指定します。

ここで指定する型パラメータ名は、SELECT文の結果がマッピングされるDTO型を指定します。

このDTO型の調査として、Daoインタフェースと同名のsqlMap(XML)ファイルで定義されている\
<select id="Daoメソッド名" resultType=”xxx.xxx.UserOutput”>のresultType属性値(FQCN)、\
またはこのDaoを使用しているビジネスロジックでDBコレクタの戻り値として\
使用されている型を使用します。

【変更前】

.. code-block:: java

  public interface UserDao {

      // omitted.

      void collectUser(Object object, ResultHandler handler);

      // omitted.

【変更後】

.. code-block:: java

  public interface UserDao {

      // omitted.

      void collectUser(Object object, ResultHandler<UserOutput> handler);

      // omitted.


**[Appendix]**

ライブラリを更新する方法
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
依存ライブラリを更新するためにdistributionファイルを再作成してください。\
再作成したdistributionファイルを実行環境に配置しなおしてください。また、併せて実行時のクラスパスを設定するshell、又はbatファイルをバージョンアップ後のライブラリが読み込まれるように修正してください。

**[参考]**

mavenコマンドを使用してdistributionファイルを再生成しない場合は、実行時に参照するlibフォルダ(クラスパス)の依存ライブラリを更新してください。

 .. note:: **distributionファイルについて**

  | 作成したプロジェクトを実行ファイルとしてパッケージングする際に作成されるファイルです。このファイルを展開すると、実行時に必要なライブラリ(jar)がlibフォルダ配下に配置されています。

 .. note:: **distributionファイルを作成する方法**

  | distributionファイルを再作成するには、``mvn package`` コマンドを実行してください。
