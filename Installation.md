# Install
## パッケージ化されたものの場合
DLしたzipを解凍し`Aschenputtel.exe`をダブルクリックすれば起動します。

## ソースコードから起動する場合
1. コマンドラインを起動し`npm install`します
1. `./node_modules/.bin/electron .`で起動します

# Initial Setting
画面表示の設定を一部変更する必要があります。  
以下はモバマスの画面内の操作です。

1. [メニュー]から[設定]をクリック
1. [画面表示サイズ設定]をクリック
1. [拡大表示する]を選択し[設定を変更する]

この設定を行うことでウィンドウ幅に合わせてモバマスが表示されます。


***

# Uninstall
アンインストールする場合は Aschenputtel のフォルダ以外にCookieなどが格納されているフォルダも削除するのが懸命です。

Windowsの場合は`%USERPROFILE%/AppData/Roaming/aschenputtel`を削除します。

