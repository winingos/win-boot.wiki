#redis
### 1.常用命令行
>redis-cli    
>recis-cli -h host -p port    
>ttl key  //有效时间 s    

>keys pattern //?*[]

>get set del

>EXISTS key 

>expire key 5   //s

### 2.linux下批量删除
`redis-cli -a redis-pwd -n 0 keys "preffix*" | xargs redis-cli -p 6379 -a redis-pwd -n 0 del`
