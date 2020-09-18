This page describes how is p2rank online deployed on our servers. 

## Design decisions
These sections comment on the main decision that we made regarding the deployment.

### Use Docker
Although it would be possible to install p2rank online and all its dependencies locally, we decide to employ Docker. 
This forces us to keep the [Docker] image up-to-date.
Besides, it also makes it easier to replicate the deployment on other servers.

### NginX behind NginX
We decide to run an instance of [NginX] on the host. 
This instance is responsible for handling HTTPS certificates.
It is thus independent of p2rank online and thus can be used to host other applications as well.

This instance proxy request to [NginX] inside *p2rank-web-api-gateway*.
We are not aware of any issues with running two [NginX] instances in a row. 
On the other hand, this approach helps us to fully use p2rank online [Docker] images.
Also, it makes it possible to run multiple p2rank online instances. 
Multiple instances can be used for example to have developed and production version running.

## Used paths
| Path | Content|
| ---------------------------------------- | ---------------------------- |
| /data/conservation/blast-database        | *Blast database*. |
| /data/conservation/hssp/                 | Conservations computed from *HSSP* as retrieved from the original server. |




[NginX]: <http://nginx.org/>
[Docker]: <https://www.docker.com/>