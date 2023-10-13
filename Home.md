Welcome to the overlaytools wiki!

## 使い方

### ダウンロード

[Releases(latest)](https://github.com/ndekopon/overlaytools/releases/latest)にあるoverlaytools-YYYYmmdd.zip をダウンロードする。
読み書き権限のあるフォルダに解凍する。


### Apex Legends側の設定

`C:\Users\<UserName>\Saved Games\Respawn\Apex\assets\temp\live_api\` 配下に `config.json` を配置する。
※<UserName>の部分は自分の環境に置き換える
配置するファイルは以下の通り。

```ini
{
	"settings": {
		"cl_liveapi_use_v2": true,
		"cl_liveapi_use_websocket": true,
		"cl_liveapi_allow_requests": true,
		"cl_liveapi_ws_retry_count": 5,
		"cl_liveapi_ws_retry_time": 5,
		"cl_liveapi_ws_timeout": 300,
		"cl_liveapi_ws_keepalive": 10,
		"cl_liveapi_use_protobuf": true,
		"cl_liveapi_pretty_print_log": false
	},
	"servers": [
		"ws://127.0.0.1:20080"
	]
}
```

Steam/EA Appのゲームのプロパティから、起動オプションに以下を追加する。

```
+cl_liveapi_enabled 1
```

### 起動手順

1. apexliveapi_proxy.exe を起動する
2. webapi-config.exe を起動する(管理画面)
3. Apex Legendsを起動する

※管理画面
![image](https://github.com/ndekopon/overlaytools/assets/92087784/c890db5b-e8eb-471b-acda-208c08c2c302)
