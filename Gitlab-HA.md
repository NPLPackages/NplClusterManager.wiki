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


## Redis

