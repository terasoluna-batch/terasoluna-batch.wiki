$old version$から$new version$への移行について
================================================================================

.. only:: html
 
 .. contents:: 目次
    :depth: 2
    :local:

$new version$での主な変更点
--------------------------------------------------------------------------------

$new version$での主な変更点。

* 変更点1
* 変更点2
* 変更点3

変更点1
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
変更点概要1

変更点2
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
変更点概要2

変更点3
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
変更点概要3

$old version$から$new version$への移行手順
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
      - MavenSingle Projects
    * - 1.
      - 依存ライブラリの更新
      - **Required**
    * - 2.
      - 移行手順2
      - **Required by case**
    * - 3.
      - 移行手順3
      - Optional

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
      - $old version$.RELEASE
      - **$new version$.RELEASE**
      -

**[手順の必要なケース]**

この対応は必須になります。

**[変更方法]**

プロジェクトのpom.xmlを更新します。
<properties>セクションの<terasoluna-fw-batch.version>のプロパティ値を
$old version$.RELEASEから$new version$.RELEASEに変更してください。

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>$old version$.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

【変更前】

.. code-block:: xml

  <properties>
  <!-- omitted -->
      <!-- dependency version -->
      <terasoluna-fw-batch.version>$new version$.RELEASE</terasoluna-fw-batch.version> <!-- ### Need to edit ### -->
  <!-- omitted -->
  </properties>

**[参考]**

参考情報・補足情報

[Step 2] 移行手順2
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
移行手順2概要

**[手順の必要なケース]**

以下のケースと一致する場合、次の修正を行ってください。

  * ～の場合

**[変更方法]**

変更方法

**[参考]**

参考情報・補足情報

[Step 3] 移行手順3
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**[手順の必要なケース]**

この手順はオプションですが、次の修正を適用することを推奨します。

この手順は任意です。必要な場合、次の修正を行ってください。

**[変更方法]**

変更方法

**[参考]**

参考情報・補足情報