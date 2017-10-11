### 安裝 MySQL

    sudo apt-get install mysql-server

然後設定MySQL root user的密碼等

建立Piwik用的資料庫

    sudo mysql -p  (然後輸入密碼)
    CREATE DATABASE DB的名稱;
    CREATE USER 'piwik(或其他名字)'@'localhost' IDENTIFIED BY '新的DB密碼';
    GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON DB的名稱.* TO 'piwik'@'localhost';
    exit
