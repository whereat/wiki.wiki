![](https://github.com/whereat/wiki/blob/master/images/CI.png)

This should allow us to deploy application code changes without needing to also create a new Docker image for higher environments.

##Deployment
We've chosen to utilize Docker to maintain portability and ease of configuration for deploying our applications. Our environment has the following requirements:
* Can run a Docker container
* Load balancing
* Automatic application scaling

AWS has decoupled their services to the point where fulfilling these requirements can be done in multiple fashions. Our options with AWS are as follows:
* EC2 only
  * All configurations are manual
  * Software for hosting, clustering, and deploying docker containers is not provided
  * Maximum portability, could move to any linux machine without vendor lock in
* EC2 container service
  * Most configuration is manual
  * Software for hosting, clustering and deploying docker containers is provided, but must be managed and configured
  * Minimum portability. Configuration is AWS specific and we're using AWS proprietary software
* ElasticBeanstalk
  * Most configuration is automatic, manual configuration is simple
  * Software for hosting, clustering and deploying docker containers is provided and automatically managed
  * Medium portability. Even though we're locked into AWS proprietary software but our configuration is a just a Dockerfile.

We've opted to use ElasticBeanstalk due to it's minimal set up time, as well as it's AWS agnostic configuration (a simple Dockerfile). 

If we were to change hosting providers in the future, it would be necessary to find a provider that offers Docker specific services. This is not a foreseeable issue due to Docker's current popularity.
