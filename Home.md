## 使い方

### ダウンロード＆インストール

#### MSIインストーラーの場合

[Releases](https://github.com/ndekopon/overlaytools/releases/latest) の `Assets` にある `overlaytools-installer.msi` をダウンロードする。  
ダウンロード後、実行することでスタートメニューに `overlaytools > apexliveapi_proxy` と `overlaytools > webapi-config` が追加される。

![image](https://github.com/user-attachments/assets/b33db12a-cbd4-463d-bf7f-c0c40ce0dbf6)

※実際のファイル類は `%LocalAppData%\overlaytools` に存在する。
![image](https://github.com/ndekopon/overlaytools/assets/92087784/a58ea6c0-8ade-4033-82db-4702bb70ff11)


#### ZIPファイルの場合

[Releases](https://github.com/ndekopon/overlaytools/releases/latest) の `Assets` にある `overlaytools-YYYYmmdd.zip` をダウンロードする。  
読み書き権限のあるフォルダに解凍する。

(参考) 2023/10/14時点のZIPの中身  
![image](https://github.com/ndekopon/overlaytools/assets/92087784/0df9cbdf-e938-49e1-81bb-c7b7b76b1625)


### Apex Legends側の設定

1. apexliveapi_proxy を起動する
2. webapi-config を起動する(管理画面)

webapi-config で、左メニューの `設定` を開き、`設定書き込み` を押下する。

![image](https://github.com/user-attachments/assets/bfe6a9cb-0161-459d-bd47-d367eb8dc3b0)


Steam/EA Appのゲームのプロパティから、起動オプションに以下を追加する。

```
+cl_liveapi_enabled 1
```

### OBS Studio側の設定

OBSを起動し、ソースに`ブラウザ`を追加  
![image](https://github.com/ndekopon/overlaytools/assets/92087784/78c4b6f8-8e1e-4886-a8dd-8aabe30f83f2)


わかりやすい名前をつけて新規作成  
![image](https://github.com/ndekopon/overlaytools/assets/92087784/6e5c4be0-31bf-4f31-9330-607acc2950d9)


ローカルファイルにチェックを入れ、参照をクリックして出てきたダイアログに以下を入力する。

```
%LocalAppData%\overlaytools\htdocs\base-overlay.html
```

![image](https://github.com/ndekopon/overlaytools/assets/92087784/482f23d4-ddcf-45c0-b23a-324c503c7ea6)


※MSIインストーラーではない場合は、解凍したファイルの中の `htdocs\base-overlay.html` を指定する。  
幅、高さを1920px,1080pxに指定し、CSSはデフォルトのまま、または削除してOKを選択する。  
※画像は`E:\overlaytools`に解凍したので`E:\overlaytools\htdocs\base-overlay.html`を指定  
![image](https://github.com/ndekopon/overlaytools/assets/92087784/7a113758-3e0d-423d-80e3-4d2fd9bae329)

最新の試合結果や、総合試合結果を表示する場合は、同様に以下のHTMLを指定してブラウザソースを作成する。

```
■最新試合結果オーバーレイ
%LocalAppData%\overlaytools\htdocs\base-singleresult-overlay.html

■最新試合詳細戦績オーバーレイ
%LocalAppData%\overlaytools\htdocs\base-singleresultdetail-overlay.html

■総合試合結果オーバーレイ
%LocalAppData%\overlaytools\htdocs\base-totalresult-overlay.html
```


### 起動手順

1. apexliveapi_proxy を起動する
2. webapi-config を起動する(管理画面)
3. Apex Legendsを起動する
4. OBS Studioを起動する(もしくはソースの再読み込みボタンを押す)

※本体動作画面(`apexliveapi_proxy`)  
![image](https://github.com/user-attachments/assets/3b7d5639-223c-4b9f-b8c2-5106cfaf8ef9)


※管理画面(`webapi-config`)  
![image](https://github.com/user-attachments/assets/ff23fe87-0304-49a3-ad08-89e0fd8620a0)


## 管理画面での設定

### トーナメント設定 ※必須

マッチリザルトとチーム設定はトーナメント毎に保存される。  
累計ポイント計算の区切りをつけるため、カスタム大会毎にトーナメントを変更する必要がある。

左メニューの `トーナメント` > `新規作成・選択` を選び、`トーナメント新規作成`の入力欄にトーナメントの名前を入力する。  
![image](https://github.com/user-attachments/assets/c949ae32-1f76-481a-af32-bad013b2ed50)

トーナメントが作成されると以下のようにトーナメントが選択された状態になる。  
![image](https://github.com/user-attachments/assets/2d93ec17-4f46-4c9b-8d4f-5b107c0eaa4b)


### オブザーバー設定 ※必須

自分のオブザーバーIDを選択する。
というのもオブザーバーのカメラ変更イベントは、マッチに参加している全員のイベントが飛んでくる。
LiveAPI単独では自分のイベントは区別がつかない。そのため自分のIDを選択して区別をつける。

左メニューの `オブザーバー` > `オブザーバー選択` を選ぶ。  

ApexLegendsを起動し、カスタムマッチを作成してオブザーバーに入る。(マッチは始めなくてよい)

その状態で `カスタムロビーから取得` のボタンをクリックすることで表にIDと名前が表示されるので、自分の名前を選択する。

![image](https://github.com/user-attachments/assets/35b899a6-02d5-4307-8234-71a9edd5d9bc)
