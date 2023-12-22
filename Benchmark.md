# Proxy
+ [predixy](https://github.com/joyieldInc/predixy)
+ [twemproxy](https://github.com/twitter/twemproxy)
+ [codis](https://github.com/CodisLabs/codis/)
+ [redis-cerberus](https://github.com/projecteru/redis-cerberus)
+ [corvus](https://github.com/eleme/corvus)

# Platform
Name | Detail
---|---
CPU | AMD Ryzen 7 1700X Eight-Core Processor 3.775GHz
Memory | 16GB DDR4 3000
OS | x86_64 GNU/Linux 4.10.0-27-generic #30~16.04.2-Ubuntu
predixy | Version[1.0.1](https://github.com/joyieldInc/predixy/releases/tag/1.0.1)
twemproxy | Version[0.4.1](https://github.com/twitter/twemproxy/releases/tag/v0.4.1)
codis | Version[codis3.2.0-go1.8.1-linux.tar.gz](https://github.com/CodisLabs/codis/releases/tag/3.2.0)
cerberus | github[8d68a5d](https://github.com/projecteru/redis-cerberus/commit/8d68a5d926271ba30359b387064ea1bc1eb68755)
corvus | Version[0.2.6](https://github.com/eleme/corvus/archive/v0.2.6.tar.gz)

# Deploy
Proxy | Redis
---|---
predixy | 3 redis-servers running in Redis Cluster
twemproxy | 3 redis-servers running with hash CRC16 and distribution modula
codis | 3 codis-servers running
cerberus | 3 redis-servers running in Redis Cluster
corvus | 3 redis-servers running in Redis Cluster

# Single thread SET/GET benchmark

## Command

    $ redis-benchmark -p xxx -t set,get -r 3000 -n 1000000 -d xxx

## Result
![image](https://raw.githubusercontent.com/joyieldInc/predixy/master/doc/bench/1.0.1/st_set_get.png)

# Single thread PIPELINE SET/GET benchmark

## Command

    $ redis-benchmark -p xxx -t set,get -r 3000 -n 5000000 -P 20 -d xxx

## Result
![image](https://raw.githubusercontent.com/joyieldInc/predixy/master/doc/bench/1.0.1/st_pipeline_set_get.png)
redis-benchmark limit the result when datasize >= 2048 for predixy/twemproxy/corvus in get command

# 2 threads PIPELINE SET/GET benchmark

## Command

    $ redis-benchmark -p xxx -t set,get -r 3000 -n 10000000 -P 20 -d xxx

## Result
![image](https://raw.githubusercontent.com/joyieldInc/predixy/master/doc/bench/1.0.1/mt_pipeline_set_get.png)
redis-benchmark limit the result when datasize >= 1024 for predixy in get command
