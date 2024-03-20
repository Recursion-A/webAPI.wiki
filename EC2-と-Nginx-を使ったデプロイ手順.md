## 前提条件
- AWS アカウントがあること
- EC2 インスタンス (Ubuntu) が起動していること
- 独自ドメインが登録されており、ドメイン管理サービスへのアクセスが可能であること

## 1. EC2インスタンスへの SSH 接続
```
ssh -i キーペアファイル.pem ubuntu@インスタンスのパブリックIPv4アドレス 
```

## 2. GitHubへの接続
```
sudo apt update
sudo apt install gh
gh auth login
```

画面表示に従って設定をしていく。

プロトコルは SSH を選択。

最終的に 「Logged in as GitHubのユーザー名」とターミナルに表示されたら成功。

接続が確立されたら対象のリポジトリをクローンする。

## 3. Nginxのインストール

```
sudo apt update
sudo apt install nginx
```

- インストールの確認
```
nginx -v # バージョンが表示されたら正常にインストールが完了している。
```

- サービスの再起動
```
sudo systemctl restart nginx
```

![Nginxのデフォルト画面](https://recursionist.io/img/dashboard/lessons/projects/welcome-nginx.png)

インスタンスの IPアドレス or DNS をブラウザに貼り付けると、上の画面が表示される。

## 4. サブドメインのDNS設定

DNS プロバイダーの管理画面で以下のように設定を行う

```
# ドメイン設定
タイプ： A
サブドメイン：　　# 空欄
値： EC2 インスタンスのパブリック IP アドレス or Elasticアドレス

# フロントエンド用のサブドメイン
タイプ： CNAME
サブドメイン：　recursion-a
値： ドメイン名

# バックエンド用のサブドメイン
タイプ： CNAME
サブドメイン：　　recursion-a-api
値： ドメイン名
```

## 5. サーバーの設定

- ディレクトリの設定
```
sudo mkdir -p /var/www/プロジェクト名/public
```

- ファルダの所有者を現在のユーザー（Ubuntu）に変更
```
sudo chown -R $USER:$USER /var/www/プロジェクト名/public
```

- シンボリックリンクの作成
```
sudo ln -s ~/クローンしたリポジトリのパス /var/www/プロジェクト名/public
```

- 確認
```
ls -la /var/www/プロジェクト名/public
total 8
drwxr-xr-x 2 ubuntu ubuntu 4096 Mar 11 06:54 .
drwxr-xr-x 3 root   root   4096 Mar 11 06:53 ..
lrwxrwxrwx 1 root   root   28 Mar 11 06:54 プロジェクト名 -> /home/ubuntu/クローンしたリポジトリのパス
```

- Nginx の権限設定の変更
```
cd ..
chmod 755 ~
ls -la

total 12
drwxr-xr-x  3 root   root   4096 Mar 11 06:42 .
drwxr-xr-x 19 root   root   4096 Mar 18 13:03 ..
drwxr-xr-x  9 ubuntu ubuntu 4096 Mar 20 02:13 ubuntu # 所有者が Ubuntu になっているか確認
```

- シンボリックリンクの確認

```
ls -l /var/www/プロジェクト名/public

total 0
lrwxrwxrwx 1 ubuntu ubuntu 28 Mar 11 06:54 プロジェクト名 -> /home/ubuntu/クローンしたリポジトリのパス
```

```
ls -l /var/www/プロジェクト名/public/プロジェクト名/  # リポジトリ内のファイルが表示されているか確認
```

## 6. Nginxの設定

- 設定ファイルの編集
```
sudo vim /etc/nginx/sites-available/サブドメイン名.ドメイン名
```

### フロントエンド

```
server {
    listen 80;
    listen [::]:80;

    root /var/www/プロジェクト名/public/メインのHTMLファイルまでのパス;
    index index.html;

    server_name サブドメイン名.ドメイン名;

    location / {
        try_files $uri $uri/ =404; # デフォルト
        # or
        try_files $uri $uri/ /index.html; # フロントエンドでルーターを使っている場合
    }
}
```

### バックエンド
```
server {
    listen 80;
    listen [::]:80;

    server_name サブドメイン名.ドメイン名;

    location / {
        proxy_pass http://localhost:ポート番号;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```


- 設定ファイルのショートカットを作成
```
sudo ln -s /etc/nginx/sites-available/サブドメイン名.ドメイン名 /etc/nginx/sites-enabled/
```

- Nginx の再起動

```
sudo nginx -t
sudo systemctl restart nginx
```

ブラウザで サブドメイン名.ドメイン名 にアクセスしてindex.htmlが表示されるか確認

## 7. HTTPS設定

- Certbotのインストール
```
sudo snap install core
sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
certbot --version # バージョンが表示されたらOK
```

- Certbotの実行

```
sudo certbot --nginx -d サブドメイン名.ドメイン名
sudo vim /etc/nginx/sites-available/サブドメイン名.ドメイン名  # Certbot によりファイルが変更されているか確認
```

- Certbotの更新について

Let's Encrypt から発行される証明書の有効期限は、デフォルト（初期設定）で 90 日間

Certbot は、自動的に証明書の更新を行うスクリプトを生成し、システム管理ツールである systemd にそのスクリプトを追加

この自動更新スクリプトの役割は、証明書の有効期限が残り 30 日となったとき、その証明書を更新するというもの

証明書の有効期限が切れる前に、自動的に新しい証明書を取得し、常に有効な証明書を保持することができる

```
sudo certbot renew --dry-run  # 自動更新プロセスのテスト
```
