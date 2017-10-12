### 安裝 MySQL

    sudo apt-get install mysql-server

然後設定 MySQL root user 的密碼等...

建立Piwik用的資料庫

    sudo mysql -p  (然後輸入剛才設定的密碼)
    CREATE DATABASE 自訂資料庫名稱;
    CREATE USER 'piwik(或其他名字)'@'localhost' IDENTIFIED BY '新的資料庫密碼';
    GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON 自訂資料庫名稱.* TO 'piwik(或其他名字)'@'localhost';
    exit
