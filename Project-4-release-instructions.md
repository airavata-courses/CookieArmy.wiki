### Release 4 architecture diagram

![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/a4arch.JPG)

## Tasks Accomplished

* Implemented OpenID for Authentication
* Implemented Load balancing  TACC and IU using HaProxy
* Implemented Blue Green Deployment for UI of both IU and TACC 
* Implemented separate Jenkins for IU and TACC servers for CI/CD  availability
* UI improvements-implemented all the issues which were previously raised.


## UI Details

| Service       | Link  |
|:-------------:| -----:|
|MAIN UI |http://149.165.168.117:80|
|MAIN UI Stats|http://149.165.168.117/haproxy?stats|
|IU UI|http://149.165.170.196:8100/|
|IU BLUE|http://149.165.170.196:8200/|
|IU GREEN|http://149.165.170.196:8300/|
|TACC IU |http://129.114.104.73:8100/  |
|TACC BLUE IU |http://129.114.104.73:8300/|
|TACC GREEN IU |http://129.114.104.73:8200/|
|IU Jenkins|http://149.165.170.196:8080/|
|TACC Jenkins|http://129.114.104.159:8080|

## Setting up of  HAProxy 

We have set up an HAProxy between IU UI and TACC UI.
This UI will be given to the end client.

## Setting up of Blue Green Deployment

We have setup  Blue Green for UI on both the environments. We have created separate branches in Github and separate jobs in Jenkins for both UI and TACC. At any point of time, 2 versions of each microservice are deployed on the server to ensure that if the newer update is working fine and if everything is tested then traffic will be routed to this newer version. To switch to this newer service we are making use of docker HAProxy service where we will update the image to point to the newer version with zero downtime.


## BLUE GREEN IMPLEMENTATION TESTING

BLUE GREEN has been on TACC Servers

First run this on one of your servers which has docker

docker run --rm bretfisher/httping -i .1 -G -s -Y http://129.114.104.73:8100/


Then login on Tacc server(For Server details contact us on the same mail chain with your public key)
Then check docker service ui is using which image

For example-

#### docker service ls

#### szg362l727sr        ui                      replicated          1/1                 iarora/haproxy_green:latest            *:8100->80/tcp

* then update ui service to point it to use another image

* Use the below commands based on the new image you want to run

1) docker service update --update-order start-first --image iarora/haproxy_green ui
 
2)  docker service update --update-order start-first --image iarora/haproxy_blue

check the httping status running to find  disruptions if any  
once again check the TACC IU ui if the update has been done 


All IP address

For checking Fault tolerance

IU Services

EMAIL

http://149.165.171.121:3000/

http://149.165.170.128:3000/

http://149.165.156.109:3000/

http://149.165.169.156:3000/

http://149.165.171.36:3000/

DB1

http://149.165.171.121:8082/offering/

http://149.165.171.121:8082/offering/

http://149.165.170.128:8082/offering/

http://149.165.156.109:8082/offering/

http://149.165.169.156:8082/offering/

http://149.165.171.36:8082/offering/

DB2

http://149.165.171.121:8083/request

http://149.165.170.128:8083/request

http://149.165.156.109:8083/request

http://149.165.169.156:8083/request

http://149.165.171.36:8083/request

Auth

http://149.165.171.121:7998/

http://149.165.170.128:7998/

http://149.165.156.109:7998/

http://149.165.169.156:7998/

http://149.165.171.36:7998/

API Gateway

http://149.165.171.121:5000/

http://149.165.170.128:5000/

http://149.165.156.109:5000/

http://149.165.169.156:5000/

http://149.165.171.36:5000/


TACC Services


EMAIL

http://129.114.104.73:3000/

http://129.114.16.139:3000/

http://129.114.16.156:3000/

http://129.114.16.129:3000/

http://129.114.16.161:3000/


DB1

http://129.114.104.73:8082/offering/

http://129.114.16.139:8082/offering/

http://129.114.16.156:8082/offering/

http://129.114.16.129:8082/offering/

http://129.114.16.161:8082/offering/


Db2

http://129.114.104.73:8083/request

http://129.114.16.139:8083/request

http://129.114.16.156:8083/request

http://129.114.16.129:8083/request

http://129.114.16.161:8083/request


Auth

http://129.114.104.73:7998/

http://129.114.16.139:7998/

http://129.114.16.156:7998/

http://129.114.16.129:7998/

http://129.114.16.161:7998/


API Gateway

http://129.114.104.73:5000/

http://129.114.16.139:5000/

http://129.114.16.156:5000/

http://129.114.16.129:5000/

http://129.114.16.161:5000/





