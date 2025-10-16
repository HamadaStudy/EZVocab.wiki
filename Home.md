# アーキテクチャ
- ViewModelはデータレイヤーからデータを取得することにのみ興味があり中身はどうでも良い→Failure/Success型のデータが返ってくるようにrepositoryでプラットフォーム間の差を吸収
- repositoryからは`Result<T>`クラスを返す様に統一？
- repositoryは複数のview modelから参照される可能性がある→riverpodで状態管理
- firebase_authなどAPI側が提供してくれているクラスはService層に分類される？


# Riverpod
- Providerが監視している状態`ref.watch()`が変化するたびにウィジェットを再構築する
- ViewModelで無理に状態管理するデータを保持する必要はない？`AsyncValue<void>`型にしてローディング状態とエラー状態だけを管理するという運用も可能？

# Freezed
- ファクトリーメソッドによって生成するインスタンスを切り替えられるデータ型を簡単に実装してくれる
- イミュータブルにも対応

# 備忘録
- compass_appの起動
> - pubspec.yamlのworkspace行をコメントアウト
> - freezed_annotationをアップグレード