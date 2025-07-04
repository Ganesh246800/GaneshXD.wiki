docker network create --driver overlayer vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 


Loginto Ngrok 

docker run --name supergrok -d jpetazzo/supergrok 

docker logs supergrok

docker run --net host -ti jpetazzo/ngrok https 10.0.3.5:8000


docker service create --name redis --network vote redis 

docker service ls 


docker run --net host -ti jpetazzo/ngrok https 10.0.3.3:8000

Node 2* last ngrok