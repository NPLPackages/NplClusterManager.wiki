# Gitlab Highly Available
![Configuration](https://docs.gitlab.com/ce/administration/img/high_availability/active-active-diagram.png)

### Simplify
* node-gitlab01.invalid – 10.8.0.10
* node-gitlab02.invalid – 10.8.0.11
* node-pgsql01.invalid – 10.8.0.12 and 10.8.0.13
* A node to run NFS server and HAproxy