[Docker-compose](https://docs.docker.com/compose/overview/) can be used to all of the containers together so that they are deployed together/have all of the right IP/Ports setup. 

Docker-swarm can enable [auto-scaling](https://botleg.com/stories/auto-scaling-with-docker/) that can be made automatic with a bit more research on integrating queue size as the scaling metric. Docker-swarm can also be [placed behind a load balancer](https://botleg.com/stories/load-balancing-with-docker-swarm/).

[AWS EC2 Container Service](https://aws.amazon.com/ecs/getting-started/) is one option for deploying the app. There are many examples on how to do it, [here's one](https://carthrottle.io/deploying-with-docker-aws-67242184d3c8#.xeclyup8n). We can also chose to deploy on Digital Ocean using compose/swarm, but may have less flexibility on scaling, but [perhaps not](https://42notes.wordpress.com/2015/04/15/create-manage-a-docker-swarm-cluster-on-digital/).

Needs more research on pros/cons/timing as we get closer to needing to solve these problems.