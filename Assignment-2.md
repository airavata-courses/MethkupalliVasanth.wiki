* RabbitMQ messaging using RPC calls- Done
* Dockerizing the microservices- Done
* Creating an Instance on Jetstream and linking it to Jenkins - Done
* Continuous integration using Jenkins- Enabled
* Testing the docker containers and the scripts - Done.

Architecture:

![Description](https://github.com/airavata-courses/MethkupalliVasanth/blob/Assignment-2/Assignment-2/architecture-diagram/Architecture.PNG)


By hitting 
> ![alt text](https://129.114.104.38:20000)

We can access the gateway, which gives us access to the RabbitMQ queue which can be instantiated, by which the other microservices can consume from it.

> ![alt text](129.114.104.38:15672)
Gives us access to the admin dashboard of RabbitMQ, which shows us all the queues created and the consumers associated with it.

access to it, user:password guest:guest.

Currently, have implemented simple RPC calls in three different microservices and their associated terminal outputs have been displayed as logs, after discussing with the Professor.