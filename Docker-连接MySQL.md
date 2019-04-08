# 连接步骤

      PS C:\WINDOWS\system32> docker ps -a
      CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                        PORTS                               NAMES
      1d3d41c534ff        mysql               "docker-entrypoint.s…"   43 minutes ago      Exited (255) 25 minutes ago   0.0.0.0:3306->3306/tcp, 33060/tcp   mysql
      PS C:\WINDOWS\system32>
      PS C:\WINDOWS\system32>
      PS C:\WINDOWS\system32> docker rm -f 1d3d41c534ff
      1d3d41c534ff
      PS C:\WINDOWS\system32>
      PS C:\WINDOWS\system32>
      PS C:\WINDOWS\system32> docker images
      REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
      mysql               latest              7bb2586065cd        12 days ago         477MB
      PS C:\WINDOWS\system32> docker run --name mysql  -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password -d mysql
      80338cd8a3762b64047147d8da80e6bdaa919be92dc1474e62f13337438d1d9a
      PS C:\WINDOWS\system32> docker ps -a
      CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                                NAMES
      80338cd8a376        mysql               "docker-entrypoint.s…"   About a minute ago   Up About a minute   33060/tcp, 0.0.0.0:32768->3306/tcp   mysql
      PS C:\WINDOWS\system32> docker start 80338cd8a376
      80338cd8a376
      PS C:\WINDOWS\system32>
      PS C:\WINDOWS\system32>
      PS C:\WINDOWS\system32>
      PS C:\WINDOWS\system32> docker exec -it mysql bash
      root@80338cd8a376:/# mysql -uroot -p
      Enter password:
      Welcome to the MySQL monitor.  Commands end with ; or \g.
      Your MySQL connection id is 8
      Server version: 8.0.15 MySQL Community Server - GPL
      
      Copyright (c) 2000, 2019, Oracle and/or its affiliates. All rights reserved.
      
      Oracle is a registered trademark of Oracle Corporation and/or its
      affiliates. Other names may be trademarks of their respective
      owners.
      
      Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
      
      mysql> grant all privileges on *.*  to 'root'@'%' ;
      Query OK, 0 rows affected (0.04 sec)
      
      mysql> ALTER user 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'password';
      Query OK, 0 rows affected (0.23 sec)
      
      mysql> grant all privileges on *.* to root@'%';
      Query OK, 0 rows affected (0.08 sec)
      
      mysql> grant all privileges on *.* to root@localhost;
      Query OK, 0 rows affected, 1 warning (0.07 sec)
      
      mysql> FLUSH PRIVILEGES;
      Query OK, 0 rows affected (0.16 sec)
