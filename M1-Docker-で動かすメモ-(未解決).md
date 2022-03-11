**注意: 未解決です**

M1 Pro で Docker Desktop が遅すぎてキレたので Rancher Desktop を使う。

まず

```
$ brew uninstall --cask docker
$ brew install --cask rancher
```

する。Rancher を起動するとユーティリティも一緒にインストールされるが、`usr/local/bin` にシンボリックリンクを貼る権限がなくてコケるので一旦

```
$ sudo chown $USER /usr/local/bin
```

する。次に Rancher Desktop を起動する。dockerdとか選んでおけばOKだと思われる。

Supporting Utilities に全部チェック入れると多分 docker コマンドやらが入る。
終わったら所有権をもとに戻す。

```
$ sudo chown root /usr/local/bin
```

前に Docker Desktop を使ってたゴミが残っているっぽいので `~/.docker` は消しておく。するとたぶん使えるようになる。

次に

```
docker-compose up --build -d
```

する。たぶんコケるのでコンテナに入って

```
npm i --force
```

して環境に合ったバイナリのを落としてくる。もう一回立ち上げるとたぶん動く。が、ファイル編集時の自動更新が動かんので何もわからん (CHOKIDAR_USEPOLLING=true も効かず……)

疲れたので今日はもう寝ます

