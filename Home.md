# 概要
このWikiでは外部計算機資源を利用したワークフロー実行の内、WebAPI方式で実行する場合の確認事項や、注意点を外部計算機資源を利用したいユーザーとの間で行う場合の手順を作成する。まとめた後にマニュアルにも追記予定とする。

# 作業前の準備
作業前にユーザーの環境について、調査と事前のOS関連のインストールを行う。

## python
WebAPI方式ではpython version3.xを推奨するので、この確認と必要ならインストールを行う。
### 確認方法
以下のコマンドを実行してバージョン番号が表示されなかった（コマンドが見つかりませんorcommand not found）または``` 2.x.x ```と表示された場合はpython 3.xをインストールする。

※OSへのインストールとなるので、インストール方法などはシステム管理者などにお問い合わせください。

* バージョンの確認(以下のいずれかが表示された場合
  + 3.xがあるか？
    ```
    $ python3
    Python 3.x.x
    ```
  + 3.xだった場合
    ```
    $ python --version
    Python 3.x.x
    ```

### 追加のパッケージ
pipコマンドを利用して以下のコマンドをインストールする。
* requests
* urllib3
* インストール方法(root権限で行う)
  ```
  # pip install request urllib3
  ```

※なおバージョンの確認において、python3とした時にバージョンが表示された場合は``` pip ```の代わりに``` pip3 ```を使用する。  

## git
MIntシステムのさまざまなスクリプトなどはgithubにおいて公開されている。これを取得するためにgitコマンドが必要となる。
### 確認方法
以下のコマンドを実行して、コマンドが見つかりませんまたはcommand not foundなどになった場合は、gitコマンドをインストールします。

※OSへのインストールとなるので、インストール方法などはシステム管理者などにお問い合わせください。

# 必要資材のインストール
必要資材は以下の２つです。
* WebAPI用ポーリングプログラム
* MIntシステム認証プログラム（オプション）
* 外部計算機資源利用版予測モジュールスクリプト

## WebAPI用ポーリングプログラム
[本リポジトリの公開版](https://github.com/materialsintegration/misrc_distributed_computing_assist_remote_side)をgit コマンドで取得、展開する。WebAPIを実行するユーザーでの作業となる。
### 手順
* 取得
  ```
  $ cd <展開したい場所>
  $ git clone https://github.com/materialsintegration/misrc_distributed_computing_assist_remote_side
  ```
### 利用方法
外部計算を行うユーザーで以下のコマンドを実行し、WebAPIのポーリング動作を行います。
```
$ cd <展開したい場所>
$ python3 mi-system-remote.py <識別子> https://nims.mintsys.jp <APIトークン>
```

## Mintシステム認証プログラム
この資材はオプションです。必須ではありません。ポーリングプログラムの実行をAPIトークンを使う場合は必要ありません。ポーリングプログラムは認証にAPIトークンを必要とします。このためAPIトークンを指定して、なんらかの理由で直接APIトークンを使いたくない場合、ポーリングプログラムをAPIトークンに変わりログイン名とパスワードで使用することが可能になります。この時に必要になります。インストールはroot権限で行います。

必要な場合はMIntシステム運用チームにご相談ください。

## 予測モジュールスクリプト
取得方法は都度Mint運用チームからお知らせします。資材はtar+gzで圧縮アーカイブされています。これを以下の手順で、解凍し、必要な環境変数（これも都度お知らせします）を設定します。以下の例は脆性破壊ワークフローの場合です。外部計算を実行するユーザーでの作業となります。

* 展開
  ```
  $ cd ~/
  $ tar xvfz brittle_fractuare_workflow.tar.gz
  ```
## 環境変数
お使いのシェルに以下の環境変数を設定します。
* MATHEMATICA11_2 ： Mathematicaのインストールディレクトリ（例えば/opt/Wolfram/Mathematica/11.2/Executablesなど）
* BRITTLE_FRACTURE_HOME : 展開、で展開した場所をフルパスで指定します。上記なら``` /home/<user>/misrc_brittle_factuare_workflow ```となる。
* QT_QPA_PLATFORM ： ``` offscreen ```を指定する。
* プロキシサーバー設定（必要な場合）
  + https_proxy(またはHTTPS_PROXY)

※BRITTLE_FRACTURE_HOME を設定後、ここへ設定したパスをMIntシステムチームまでお知らせください。

# 動作確認
WebAPIのポーリングの動作確認を行います。「WebAPI用ポーリングプログラム」の「利用方法」にあるコマンドを実行します。外部計算を実行するユーザーで実行します。

* 正常動作時
```
site id = 指定した識別子
base url = https://nims.mintsys.jp:50443
 token = 指定したAPIトークン
2022/01/21 08:25:43:send request https://nims.mintsys.jp:50443/mi-distcomp-api/calc-request?site_id=指定した識別子
code = 0300 / message = There is no information for accept_id(None), about the your site id(指定した識別子)
```
* 異常な場合その１：識別子の間違い
```
code = 400 / message = Your site-id(指定した識別子) does not match in the list that acceptable to.
```
* 異常な場合その２：APIトークンの間違い
```
2022/01/19 17:33:56:status code = 403 / reason = {"errors":[{"code":"0005","message":"/mi-distcomp-api/calc-requestへの実行権限がありません。"}]}
```
## 終了方法
終了するときはctrlキーとCキーを同時押して、終了します。
```
Ctrl + C スクリプト停止要求受付。。。
```
と表示されるので、最大60秒後に終了します。

