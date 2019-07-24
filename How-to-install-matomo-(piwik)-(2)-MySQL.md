### 安裝 MySQL

    sudo apt-get install mysql-server

然後設定 MySQL root user 的密碼等...

建立 Matomo 用的資料庫

    sudo mysql -p  (如果資料庫有設定密碼，用 -p 參數)
    CREATE DATABASE 自訂資料庫名稱;
    CREATE USER 'piwik(或其他名字)'@'localhost' IDENTIFIED BY '新的資料庫密碼';
    GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON 自訂資料庫名稱.* TO 'piwik(或其他名字)'@'localhost';
    exit
### 可能的效能優化
MySQL 的速度是整個 Matomo 伺服器的瓶頸之一。  
參照[這個問題](https://serverfault.com/a/521989)和[這篇文章](http://yaocoder.blog.51cto.com/2668309/1542173)，我嘗試增加了兩件設定到`/etc/mysql/mysql.conf.d/mysqld.cnf`：  

    # /etc/mysql/mysql.conf.d/mysqld.cnf
    # 或是
    # /etc/mysql/my.cnf
    sync_binlog = 0  #預設是1
    innodb_flush_log_at_trx_commit = 2  #預設是1

應該有變快一點。
[這篇測試文章](http://blog.itpub.net/22664653/viewspace-1063134/)表示，前者設為0速度最快但是比較不安全，預設1的話每次的 SQL 紀錄都會被刷新到硬碟，設為 N (例如100~500間)，比較折衷。