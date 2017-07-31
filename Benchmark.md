# Proxy
+ [predixy](https://github.com/joyieldInc/predixy)
+ [twemproxy](https://github.com/twitter/twemproxy)
+ [codis](https://github.com/CodisLabs/codis/)
+ [redis-cerberus](https://github.com/projecteru/redis-cerberus)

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

# Deploy
Proxy | Redis
---|---
predixy | 3 redis-servers running in Redis Cluster
twemproxy | 3 redis-servers running with hash CRC16 and distribution modula
codis | 3 codis-servers running
cerberus | 3 redis-servers running in Redis Cluster

# Single thread SET/GET benchmark
## redis-benchmark

 $ redis-benchmark -p xxx -t set,get -r 3000 -n 1000000 -d xxx

## Result
