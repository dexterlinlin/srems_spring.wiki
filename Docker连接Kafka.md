# <a href="https://blog.csdn.net/belonghuang157405/article/details/82149257" target="_blank">参考步骤</a>
 
# 创建CAR_NUMBER的Topic
   
     PS E:\Code\MockSecKill> docker ps -a
     CONTAINER ID        IMAGE                    COMMAND                  CREATED             STATUS              PORTS                                                NAMES
     5dbad4e2e584        wurstmeister/kafka       "start-kafka.sh"         13 minutes ago      Up 13 minutes       0.0.0.0:9092->9092/tcp                               mockseckill_kafka_1
     49996acc3c54        wurstmeister/zookeeper   "/bin/sh -c '/usr/sb…"   16 hours ago        Up 15 hours         22/tcp, 2888/tcp, 3888/tcp, 0.0.0.0:2181->2181/tcp   mockseckill_zookeeper_1
     30278cf97870        redis                    "docker-entrypoint.s…"   16 hours ago        Up 15 hours         0.0.0.0:6379->6379/tcp                               mockseckill_redis_1
     14c07b4226ce        mysql                    "docker-entrypoint.s…"   18 hours ago        Up 18 hours         0.0.0.0:3306->3306/tcp, 33060/tcp                    mysql
     PS E:\Code\MockSecKill> docker exec -it mockseckill_kafka_1 bash
     bash-4.4# ls -l
     total 64
     drwxr-xr-x    1 root     root          4096 Mar 29 13:10 bin
     drwxr-xr-x    5 root     root           340 Apr  9 03:25 dev
     drwxr-xr-x    1 root     root          4096 Apr  9 03:25 etc
     drwxr-xr-x    2 root     root          4096 Mar  4 15:43 home
     drwxr-xr-x    5 root     root          4096 Apr  9 03:25 kafka
     drwxr-xr-x    1 root     root          4096 Mar 29 13:10 lib
     drwxr-xr-x    2 root     root          4096 Mar 29 13:10 lib64
     drwxr-xr-x    5 root     root          4096 Mar  4 15:43 media
     drwxr-xr-x    2 root     root          4096 Mar  4 15:43 mnt
     drwxr-xr-x    1 root     root          4096 Mar 29 13:10 opt
     dr-xr-xr-x  151 root     root             0 Apr  9 03:25 proc
     drwx------    2 root     root          4096 Mar  4 15:43 root
     drwxr-xr-x    2 root     root          4096 Mar  4 15:43 run
     drwxr-xr-x    1 root     root          4096 Mar 29 13:10 sbin
     drwxr-xr-x    2 root     root          4096 Mar  4 15:43 srv
     dr-xr-xr-x   13 root     root             0 Apr  9 03:25 sys
     drwxrwxrwt    1 root     root          4096 Apr  9 03:25 tmp
     drwxr-xr-x    1 root     root          4096 Mar 29 13:10 usr
     drwxr-xr-x    1 root     root          4096 Mar  4 15:43 var
     bash-4.4# cd /opt/kafka_2.12-2.2.0/bin/
     bash-4.4# ./kafka-topics.sh --create --zookeeper zookeeper:2181 --replication-factor 1 --partitions 8 --topic CAR_NUMBER
     WARNING: Due to limitations in metric names, topics with a period ('.') or underscore ('_') could collide. To avoid issues it is best to use either, but not both.
     Created topic CAR_NUMBER.
     bash-4.4#  ./kafka-topics.sh --list --zookeeper zookeeper:2181
     CAR_NUMBER


  