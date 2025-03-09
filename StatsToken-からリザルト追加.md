## 対象バージョン

0.5.1以降のみ

## 追加先のトーナメントを選択

リザルトを追加するトーナメントを選択する。

![image](https://github.com/user-attachments/assets/ef2d1f93-d52d-4cf6-ba83-4a41b1ab8af7)

後続の作業で必要になるため、選択したトーナメントのIDをメモしておく。

## StatsTokenからデータを取得

既にリザルトが存在する場合は、「マッチ 1」などを選択し、StatsTokenを入力して「stats codeからデータを取得」を押下する。

※リザルトが存在しない場合は、トーナメントのリザルトデータが存在するフォルダ(※例:`data\tournaments\cda6e092bf98d80a70290faeeac68031\results`)に、空ファイル「0.json」を配置して管理画面を開きなおすか、管理画面で「Ctrl + R」を押す。

## JSONファイルのダウンロード

StatsTokenから取得したリザルトデータの中に勝者が決まったデータが存在する場合、JSONのリンクが生成されるため、クリックしてJSONファイルをダウンロードする。

![image](https://github.com/user-attachments/assets/b59bbe5f-5c12-4c4f-b553-b71aad356e9f)

ダウンロード先は、規定であればブラウザと同様に「ダウンロード(Downloads)」フォルダにダウンロードされる。

## ダウンロードしたJSONファイルの配置

トーナメントのリザルトデータが存在するフォルダ(※例:`data\tournaments\cda6e092bf98d80a70290faeeac68031\results`)に、リザルトを追加する。

リザルトは「0.json」から始まる連番の名前にする。

![image](https://github.com/user-attachments/assets/941d3e5c-a9d5-4d2e-8c9f-3fd682405633)

※インストーラー版の場合、スタートの「overlaytools > htdocs」で htdocsフォルダを開き、一つ上のフォルダに移動すると data フォルダが見える。

![image](https://github.com/user-attachments/assets/dadc997a-54cd-4baf-85da-0916b242a0fe)

## オーバーレイ・管理画面の再読み込み

OBSからブラウザソースを選択し、再読み込みを実施する。

管理画面で「Ctrol + R」を押下し、リロードする。