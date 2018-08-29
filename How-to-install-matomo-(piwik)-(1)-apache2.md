### 安裝 apache2  
取得 `apache2` 套件

    sudo apt-get install apache2

準備資料夾，用來放置 server 主程式和記錄檔

    sudo mkdir -p /var/www/網站名稱/public_html
    sudo mkdir -p /var/www/網站名稱/log
    sudo chown -R 使用者名稱:使用者名稱 /var/www/網站名稱/public_html
    sudo chmod -R 755 /var/www

第三行指令 chown 通常會把權限交給使用者或群組 `www-data`，因為它是 apache server 預設的使用者名稱。

接下來準備 Virtual host 設定

    sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/網站名稱.conf
    sudo nano /etc/apache2/sites-available/網站名稱.conf

修改 *.conf 裡面設定，填入以下欄位：

    ServerName 網站名稱
    ServerAlias www.網站名稱
    DocumentRoot /var/www/網站名稱/public_html
    ErrorLog /var/www/網站名稱/log/error.log
    CustomLog /var/www/網站名稱/log/access.log combined

儲存之後，啟動剛剛設定的 virtual host，並關閉預設的 host 設定

    sudo a2ensite 網站名稱.conf
    sudo a2dissite 000-default.conf
    sudo service apache2 restart

### 測試 (可跳過)

準備一個測試網頁

    nano /var/www/網站名稱/public_html/index.html

`index.html`裡面寫一個簡單的首頁：

    <html>
      <head>
        <title>Welcome to my site!</title>
      </head>
      <body>
        <h1>Success!</h1>
      </body>
    </html>

儲存剛剛的網頁檔案，
然後用瀏覽器測試吧！
網址連線到本機的`localhost`，或是用<http://伺服器網址/index.html>試試看。

### 使用 https 連線功能
先準備好一份 ssl public key + private key，通常是 *.crt 和 *.key 格式。
跟上面做的類似，需要再做一份 ssl 專用的設定檔：

    sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/網站名稱-ssl.conf
    sudo nano /etc/apache2/sites-available/網站名稱-ssl.conf

編輯設定檔內容，需要填下面兩項：
其他欄位就參照上方 http server 設定檔案裡面怎麼填就好。

    SSLCertificateFile  *.crt檔案的路徑
    SSLCertificateKeyFile  *.key檔案的路徑

儲存之後，啟動剛剛設定的 virtual host，再用 https 連線看看！

    sudo a2ensite 網站名稱-ssl.conf
    sudo service apache2 restart