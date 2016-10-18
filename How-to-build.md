依存コンポーネントなど:

* Windows 10
* Microsoft Visual Studio 2015
* Microsoft .NET Framework 4.6.1
* Windows 10 SDK
* Norma ソースコード (このリポジトリを clone すれば OK です。)


ビルド方法:

1. `ROOT/Source/Norma.sln` を VS 2015 で開きます。
2. NuGet パッケージの復元を行います。
3. 「ソリューションをすべてビルドする」を選択します。
4. PowerShell から、 `Packaging/dist.ps1` を実行します。
5. 生成された `Norma_%ARCH%_%VERSION%.zip` がビルド済みバイナリです。

なお、 `4.` のスクリプトにて、 AppVeyor の環境変数を使用しています。  
改変を行うなどをして、動くようにしてください。