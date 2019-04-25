### Release 4 architecture diagram

![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/a4.JPG)

## Tasks Accomplished

* Implemented Open ID
* Implemented Load balancing for intra-network cluster communication TACC and IU
* Implemented Blue Green Deployment 
* UI improvements-implemented all the issues which were previously raised.
* Implemented separate Jenkins for IU and TACC servers for CI/CD  availability

## UI Details

| Service       | Link  |
|:-------------:| -----:|
|MAIN UI |http://149.165.168.117:80|
|IU UI|http://149.165.171.121:8100/ |
|TACC IU |http://129.114.104.73:8100/  |
|TACC BLUE IU |http://129.114.104.73:8300/|
|TACC GREEN IU |http://129.114.104.73:8200/|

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

TACC IU BLUE UI


TACC IU GREEN UI





