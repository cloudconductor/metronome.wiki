Metronomeの使用方法
------------------
### ダウンロード
Metronome本体を以下のURLからダウンロードし、/opt/metronomeとして配置してください。

* Linux: http://download.cloudconductor.org/tools/metronome-0.1.0

### インストール
以下のコマンドでMetronomeをサービスとしてインストールします。

```
$ chmod a+x /opt/metronome
$ sudo /opt/metronome install
```

### Metronome用の設定ファイルを作成
環境に合わせて `/etc/metronome/config.yml`を作成します。

サンプル：https://raw.githubusercontent.com/cloudconductor/metronome/master/examples/config.yml

key                  | value
-------------------- | ------------------
token                | ConsulのACLトークン
host                 | Consulのホスト名
port                 | Consulのポート番号
protocol             | Consulのプロトコル(http/https)
insecure-skip-verify | HTTPSでConsul接続する際、証明書の検証を行わない
proxy-host           | HTTP/HTTPS Proxyサーバのホスト
proxy-port           | HTTP/HTTPS Proxyサーバのポート番号
no-proxy             | Proxyサーバを使わないアドレス(ホスト名かIPアドレスをカンマ区切りで指定)
shell                | execute operationで使用されるシェルへのパス(/bin/sh)
service-manager      | service operationで使用されるサービス管理ツールの種類(init / systemd)
role                 | 対象インスタンスのロール(カンマ区切り)
files                | スケジュール定義YAMLのリスト(ファイルへのパスをカンマ区切りで指定)
skippable            | 誰も実行しないタスクが発生した場合にスキップするか否か
debug                | デバッグの有効／無効

### スケジュールを定義したファイルを作成

サンプル: https://raw.githubusercontent.com/cloudconductor/metronome/master/examples/task.yml

詳細は[[Scheduling file format(ja)]]ページを参照してください。