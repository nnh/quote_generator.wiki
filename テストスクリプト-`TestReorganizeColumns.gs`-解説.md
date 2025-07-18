# テストスクリプト `TestReorganizeColumns.gs` 解説

このドキュメントは、`reorganize_columns.gs` のためのテストスクリプトの仕様と使い方について解説します。

## 概要 🧪

このスクリプトの主な目的は、本体の `reorganize_columns.gs` に含まれる各種関数が、**予期せぬデータや異常な状況に正しく対応できるか（エラーハンドリング）**を自動で検証することです。

本体コードの品質を担保し、意図しないバグを防ぐための重要な役割を担います。

---

## 使い方 🚀

GASエディタからテストを実行するには、以下の関数を選択して実行します。

| 関数名 | 実行内容 |
| :--- | :--- |
| `testReorganizeColumnsErrorHandling()` | **エラーハンドリング**のテストを一通り実行します。 |
| `testColumnOperationScenarios()` | **正常なデータ**での基本的な動作をテストします。 |
| `testCompleteWorkflow()` | 本体コードのメイン処理 `total2_3_add_del_cols()` の全体を通してテストします。 |

### 実行方法

1.  GASエディタを開き、テスト対象のスクリプトファイルを選択します。
2.  上部の「関数を選択」ドロップダウンから、上記のいずれかの関数（例: `testReorganizeColumnsErrorHandling`）を選びます。
3.  「▶ 実行」ボタンをクリックします。
4.  「実行ログ」にテストの進捗と結果が表示されます。

> **⚠️ 重要な注意点**
> `testReorganizeColumnsErrorHandling` を実行すると、実行ログに**エラーや警告が表示されます**。これらは、エラー処理が正しく機能しているかを確認するために**意図的に発生させているもの**であり、テストが成功している証拠です。

---

## コードの構造 🛠️

このスクリプトは、テストを管理・実行するための `TestReorganizeColumns` クラスを中心に構成されています。

### `TestReorganizeColumns` クラス

テスト全体のフレームワークとして機能します。

* `constructor()`: テスト結果を保存するための配列を初期化します。
* `addResult()`: 実行したテストの結果（成功/失敗、メッセージ）を記録します。
* `getSummary()`: 全テストの結果を集計し、サマリー（合計、成功数、失敗数）を生成します。
* `runAllTests()`: クラス内に定義された全てのテスト（`test...`から始まるメソッド）を順番に実行し、最後に結果をログに出力します。

### 主要なテストメソッド

各メソッドは、本体コードの特定の機能に対して、意図的に不正な値を渡し、その挙動を検証します。

* `testAddDelColumnsWithNullSheet()`
    * **検証内容**: `null`（存在しないシート）を渡しても、プログラムがクラッシュしないことを確認します。
* `testAddTargetSetterValidation()`
    * **検証内容**: 不正なデータ（`null`や無効な配列）をプロパティに設定しようとした際に、それらを正しく無視できるかを確認します。
* `testRecursiveLoopPrevention()`
    * **検証内容**: `remove_col()`メソッドが無限ループに陥らないかを、処理時間を計測することで確認します。
* `testExtractTargetSheetErrorHandling()`
    * **検証内容**: 必要な設定値が存在しない状態で関数を実行しても、エラーにならずに安全に処理を終えるかを確認します。

### 実行用コード例

```javascript
/**
 * Main test function to run all reorganize_columns tests
 * この関数を実行すると、エラーハンドリングのテストが全て実行されます。
 */
function testReorganizeColumnsErrorHandling() {
  console.log('🧪 エラーハンドリングテスト開始 (Error handling test starting)');
  console.log('⚠️  これから表示されるエラーとワーニングは全て意図的なテストです (All upcoming errors and warnings are intentional tests)');
  
  const tester = new TestReorganizeColumns();
  const result = tester.runAllTests();
  
  console.log('✅ エラーハンドリングテスト完了 (Error handling test completed)');
  return result;
}