# Gitlab Highly Available
![Configuration](https://docs.gitlab.com/ce/administration/img/high_availability/active-active-diagram.png)

### Simplify
* node-gitlab01.invalid – 10.10.10.1 - only install gitlab 
* node-gitlab02.invalid – 10.10.10.2 - only install gitlab
* node-pgsql01.invalid – 10.10.10.3 - install postgresql, redis, NFS server and HAproxy

## Configure gitlab
```
external_url 'http://gitlab-ha.invalid'
gitlab_rails['db_adapter'] = "postgresql"
gitlab_rails['db_encoding'] = "unicode"
gitlab_rails['db_database'] = "gitlab-prod"
gitlab_rails['db_pool'] = 10
gitlab_rails['db_username'] = "gitlab"
gitlab_rails['db_password'] = "somefancyandhardtoguesspass"
gitlab_rails['db_host'] = "node-pgsql01.invalid"
gitlab_rails['db_port'] = 5432
gitlab_rails['redis_host'] = "node-pgsql01.invalid"
gitlab_rails['redis_port'] = 6379
gitlab_rails['redis_database'] = 0
postgresql['enable'] = false
redis['enable'] = false
nginx['enable'] = true
nginx['redirect_http_to_https'] = true
```

## Postgresql
docker run --name db -dti -p 5432:5432 -e POSTGRES_PASSWORD=123456 -e POSTGRES_USER=gitlab postgres

## Redis
docker run -dti --name -p 6379:6379 redis


## Note
```
curl -LJO https://packages.gitlab.com/gitlab/gitlab-ce/packages/ubuntu/xenial/gitlab-ce_9.2.6-ce.0_amd64.deb/download

docker run --name db -e POSTGRES_PASSWORD=1234 -d postgres

docker run --name db -dti -p 5432:5432 -e POSTGRES_PASSWORD=123456 -e POSTGRES_USER=gitlab postgres

docker run --name db -dti -p 5432:5432 -e POSTGRES_PASSWORD=123456 -e POSTGRES_USER=gitlab postgres

docker run -v /myredis/conf/redis.conf:/usr/local/etc/redis/redis.conf --name myredis redis redis-server /usr/local/etc/redis/redis.conf

docker run -dti --name redis -p 6379:6379 redis
```

