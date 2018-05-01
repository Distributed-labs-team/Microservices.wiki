Microservices Project

Requirements:
- vision
- use cases/product backlog
- architecture diagrams
- code in git systems
- project
- features
    - agile
    - github
    - scrum
    - Team collaboration/Task/Issue tracking system
    - Continuous integration

Technologies:
- microservices
- web + service + persistence
- MongoDB, Cassandra, Postgres/Mysql
- replication(MongoDb)
- duplicate service: in-memory data grid (distributed cache): Redis, Hazelcast
- message queue: event sourcing и CQRS
- API Gateway (RESTful API)

Entities:
1. user
2. product
    1. available
    2. reserved
    3. bought
3. order

Use cases:
1. user authorization
2. user add product
3. user edit/remove product
4. user watch list of all products
5. user creates an account
6. user buy a product

Microservices
- config service
- product service (product, order)
- statistic service (log, events: view, buy)

Project architecture: https://drive.google.com/file/d/1foTE1AflskndLz90WHMo_lC87hX0Vk3p/view?usp=sharing


To run constainer use docker-compose up command. 

If product service didnt start run docker-compose restart product-service

Separate run:

1)docker run -p 8888:8888 project-config

2)docker run -p 8761:8761 project-registry

3)docker run --net=host project-product-service

travis: https://travis-ci.org/Distributed-labs-team/Microservices/branches

http://www.baeldung.com/dockerizing-spring-boot-application
