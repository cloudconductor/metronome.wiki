以下の項目ではスケジュール定義用YAMLファイルの仕様について記述します。
なお、ここで使用するサンプルは以下の構成のシステムを想定したスケジュール定義YAMLファイルとなります。

* ロードバランサー x 1台
* アプリケーションサーバ(Tomcat) x 1台
* データベースサーバ(postgresql) x 2台(内1台はread-replica)

サンプル: https://raw.githubusercontent.com/cloudconductor/metronome/master/examples/task.yml

スケジュール定義用YAMLに記述できるルート要素としては以下の5要素が存在します。

要素名                           | 概要
------------------------------- | ------------------
Environments                    | 環境変数の設定
Variables                       | 変数の設定
Defaults                        | Tasks以下に定義するタスクのデフォルト値の定義
Events                          | ノードをまたいだ実行順序の定義
Tasks                           | 各ノードで実行されるコマンドを含むタスクの定義

次項以降ではそれぞれの要素について個別に説明していきます。

Environments
====================
key: valueのマップ形式で記述し、環境変数に設定する値を定義します。


Variables
====================
key: valueのマップ形式で記述し、このファイルの中で使用可能な定数を定義します。
定義された値は`{{key}}`形式で参照が可能です。

また、/etc/metronome/config.ymlに定義された内容はデフォルトで`{{config.XXXX}}`にマップされているため、以下の内容が使用可能です。

key                             | value
------------------------------- | ------------------
{{config.token}}                | ConsulのACLトークン
{{config.host}}                 | Consulのホスト名
{{config.port}}                 | Consulのポート番号
{{config.protocol}}             | Consulのプロトコル(http/https)
{{config.insecure-skip-verify}} | HTTPSでConsul接続する際、証明書の検証を行わない
{{config.proxy-host}}           | HTTP/HTTPS Proxyサーバのホスト
{{config.proxy-port}}           | HTTP/HTTPS Proxyサーバのポート番号
{{config.no-proxy}}             | Proxyサーバを使わないアドレス(ホスト名かIPアドレスをカンマ区切りで指定)
{{config.shell}}                | execute operationで使用されるシェルへのパス(/bin/sh)
{{config.service-manager}}      | service operationで使用されるサービス管理ツールの種類(init / systemd)
{{config.role}}                 | 対象インスタンスのロール(カンマ区切り)
{{config.files}}                | スケジュール定義用YAMLのリスト
{{config.skippable}}            | 誰も実行しないタスクが発生した場合にスキップするか否か（skipppableがfalseの場合は一定時間待機した後にタスクが失敗する）
{{config.debug}}                | デバッグの有効／無効


### 例
```
variables:
  backup_directory: /var/cloudconductor/backups/postgresql

tasks:
  backup:
    description: Backup database on primary
    service: postgresql
    tag: master
    operations:
      - execute: |
          rm -rf {{backup_directory}}/*
          sudo -u postgres pg_basebackup -D {{backup_directory}} --xlog --verbose -h 127.0.0.1 -U replication
          chown -R amandabackup:disk {{backup_directory}}
```

----

Default
=================
全taskに適用されるデフォルトのパラメータを指定します。個別のtaskで上書きすることも可能です。

### 例
```
default:
  timeout: 600
```

----

Events
==================
consulイベントを受信した際の処理の流れを記述します。実際に各サーバで行う内容はTasks以下に記述し、`ordered_tasks`に全サーバを横断しての実行順序を記述します。

設定ファイルの`files`においてスケジュール定義用YAMLが複数指定された場合、`priority`の数字が小さいものから順に実行を行います。

### 例
Consul eventの`configure`を受信した場合、下記のように`events`以下に定義した`configure`部分が使用されます。
ここではどのサーバで、どのタスクを実行するかが順に記述されており、下記の例では以下の順番で処理が行われます。
タスクの定義については後述する次項のTasksを参照してください。

1. DBサーバ全てで`register_tag`タスクを実行 (Primary / Standbyの決定)
2. DBサーバのPrimaryで`configure`タスクを実行
3. DBサーバのStandbyで`configure`タスクを実行 (Primaryからのreplication開始)
4. APサーバ全てで`configure`タスクを実行 (DBサーバへの接続)
5. LBサーバで`configure`タスクを実行 (APサーバへのリバースプロキシ設定)

```
configure:
  description: Execute configure chef
  priority: 50
  ordered_tasks:
    - service: postgresql
      task: register_tag
    - service: postgresql
      tag: primary
      task: configure
    - service: postgresql
      tag: standby
      task: configure
    - service: pgpool-II
      task: configure
    - service: haproxy
      task: configure
```

### 例
全サーバで単一タスクのみを実行する場合は順序制御が不要のため、`ordered_tasks`の代わりに`task`を指定することも可能です

```
setup:
  description: Execute setup
  task: setup
```

----

Tasks/Operations
====================
各サーバ上で実行されるOperationについて記述します。

共通
------------
どのOperationにも記載できる共通パラメータです。
前項で示した`default`以下で指定することもできます。

key      | required | type         | value                         | 備考
---------| -------- | --------     | ----------------------------- | ------------
timeout  | false    | 数値         | タイムアウトまでの秒数        |

### 例
```
- chef:
    timeout: 2400
    run_list:
      - role[{{role}}_configure]
```

----

chef operation
------------
berkshelf, chefを用いて`run_list`で指定したrole, recipeの実行を行います。
task.ymlと同一ディレクトリにある`site-cookbooks`, `cookbooks`からrecipeの検索を行います。

key      | required | type   | value                         | 備考
---------| -------- | ------ | ----------------------------- | ------------
run_list | true     | リスト | 実行するrole, recipeのリスト  | {{role}}を使用すると設定ファイルで指定したroleに展開される

### 例
```
- chef:
    run_list:
      - role[{{role}}_configure]
```

※設定ファイルでroleをweb,apとした場合、`{{role}}`は以下のように `role[all_configure]`, `role[web_configure]`, `role[ap_configure]`に展開される

```
- chef:
    run_list:
      - role[all_configure]
      - role[web_configure]
      - role[ap_configure]
```

----

consul-event operation
-------------
consulに対して新しいイベントを発行します。

key       | required | type         | value                         | 備考
--------- | -------- | --------     | ----------------------------- | ------------
name      | true     | 文字列       | 発行するconsul event名        |
filter    | false    | マップ       | イベントの送付先              |
  service | false    | 文字列       |   サービス名によるフィルタ    | consul catalogに登録されたservice情報でフィルタリング
  tag     | false    | 文字列       |   タグ名によるフィルタ        | consul catalogに登録されたtag情報でフィルタリング

service, tagは [consul event](https://www.consul.io/docs/agent/http/event.html) に従います。

### 例
```
- consul-event:
    name: configure
    filter:
      service: postgresql
      tag: primary
```

----

consul-kvs operation
---------------
consulのKVSに対する読み込み／書き込み／削除を行います。
getで読み込まれた値は`variables`に定義したのと同様の扱いになるため、後続の処理で`{{XXX}}`として参照が可能です。

key       | required | type         | value                         | 備考
--------- | -------- | --------     | ----------------------------- | ------------
action    | true     | 文字列       | get, put または delete        |
key       | true     | 文字列       | 処理対象のキー                |
value     | 備考参照 | 文字列       | KVSに書き込む値               | actionがputの場合のみ必須となります
name      | 備考参照 | 文字列       | Variablesに保存するキー       | actionがgetの場合のみ必須となります


### 例
```
- consul-kvs:
    action: put
    key: cloudconductor/postgresql/failover-event/lock
    value: true
```

```
- consul-kvs:
    action: get
    key: dummy/ip_address
    name: ip_address
- execute:
    script: ping {{ip_address}}
```
----

echo operation
----------------
標準出力に文字列を出力します。

key       | required | type         | value                         | 備考
--------- | -------- | --------     | ----------------------------- | ------------
-         | true     | 文字列       | 出力する文字列                | 単一パラメータのため、key名を省略して記載します

### 例
```
- echo: dummy text
```

----

execute operation
--------------
シェルスクリプトの実行を行います。
現在は指定されたテキストをそのまま実行しますが、ファイル名を指定しての実行を行えるように変更予定です。

key       | required | type         | value                              | 備考
--------- | -------- | --------     | ---------------------------------- | ------------
file      | false    | 文字列       | 実行するファイルへのパス           | task.ymlからの相対パス、または絶対パスで指定
arguments | false    | 文字列配列   | 〃に与える引数                     | fileとの同時指定のみ可能
script    | false    | 文字列       | 実行するスクリプト                 | fileとの同時指定は不可
output    | false    | 真偽値       | 標準出力の内容をログに出すか否か   | デフォルトはtrue

### 例
```
- execute:
    output: false
    file: dummy.sh

- execute:
    script: |
      rm -rf /var/lib/pgsql/9.4/data/*
      mv {{backup_directory}}/* /var/lib/pgsql/9.4/data
      chown -R postgres:postgres /var/lib/pgsql/9.4/data
      chmod 700 /var/lib/pgsql/9.4/data
```

----

service operation
----------------
serviceの起動・停止を行います。
起動オプションまたは設定ファイルによってSysV init / systemdの切り替えが可能です

key       | required | type         | value                         | 備考
--------- | -------- | --------     | ----------------------------- | ------------
name      | true     | 文字列       | 対象のサービス名              |
action    | true     | 文字列       | start, stop, restart          |


### 例
```
- service:
    name: postgresql-9.4
    action: start
```
