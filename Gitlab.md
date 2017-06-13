# Gitlab

## Dcoekr image   
Docker hub: [https://hub.docker.com/u/gitlab/](https://hub.docker.com/u/gitlab/)    
* gitlab/gitlab-ce

## Usage
```
docker run --detach \
    --hostname gitlab.example.com \
    --publish 443:443 --publish 80:80 --publish 22:22 \
    --name gitlab \
    --restart always \
    --volume /srv/gitlab/config:/etc/gitlab \
    --volume /srv/gitlab/logs:/var/log/gitlab \
    --volume /srv/gitlab/data:/var/opt/gitlab \
    gitlab/gitlab-ce:latest
```

## Gitlab with high availability 
* [https://docs.gitlab.com/ce/university/high-availability/aws/](https://docs.gitlab.com/ce/university/high-availability/aws/)    
* [http://www.oschina.net/translate/gitlab-high-availability](http://www.oschina.net/translate/gitlab-high-availability)

