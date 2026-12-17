# UltraGrid 行選択を単一選択にしたい

UltraGrid で、行の選択を単一選択にするサンプルです。
`DisplayLayout.Override` の `SelectTypeRow` に `SelectType.Single` を指定しています。

## ポイント

- [Form1.cs](Kb6261-SampleApp1/Form1.cs): `ultraGrid1_InitializeLayout` で、`e.Layout.Override.SelectTypeRow` に `SelectType.Single` を指定しています。

詳しい解説は、KB 記事「[UltraGrid 行選択を単一選択にしたい](https://kb.jp.infragistics.com/?p=6261)」を参照してください。

## 実行方法

Visual Studio でソリューション `Kb6261-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics Windows Forms の 20.2 (`Infragistics4.*.v20.2`) を参照します。Infragistics 製品のライセンスと、該当バージョンのアセンブリが必要です。
このサンプルは、作成時点の版のまま保存しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
