### 安裝 PHP7

    sudo apt-get install php7.0 php7.0-curl php7.0-gd php7.0-cli php-xml php7.0-mbstring
    sudo apt-get install libapache2-mod-php7.0
    sudo apt-get install php-mysql

要測試 PHP 能不能動，重開 apache2 服務後，在你的`/public_html`建立一個檔案`test.php`：

    <?php
    phpinfo();
    ?>

之後用瀏覽器連線到 <http://伺服器網址/test.php>，
如果能顯示類似的資訊就代表成功安裝~
![](https://imgur.com/R0tQKf8.png)
PHP 7.0 或是 7.1+，都可以用。  
切換 php 版本可以利用`a2enmod`和`a2dismod`兩個指令。