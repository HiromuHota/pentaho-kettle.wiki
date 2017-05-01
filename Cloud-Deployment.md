# Overview

This guide will give you an example of how to deploy webSpoon to the cloud with the following requirements.

- Deploy webSpoon to the cloud
- Deploy webSpoon with plugins
- Auto-scale and load-balance

# How to deploy

To easily satisfy the requirements, this example uses the Docker image with the plugins and deploys it to AWS Elastic Beanstalk.
These are the rough steps:

1. Choose "Docker" as a Platform
2. Upload [Dockerrun.aws.json](https://raw.githubusercontent.com/HiromuHota/webspoon-docker/master/Dockerrun.aws.json) as an application code
3. Click "Configure more options" instead of "Create application", and choose "High Availability" from the Configuration presets
4. Change EC2 instance type from "t1.micro" to "t2.small" or a larger instance type
4. Wait until your application and environment are created, which will take a few minutes
5. Enable session stickiness

![Get started](images/AWS_EB_1.png)
*Click "Get started"*

![Platform](images/AWS_EB_2.png)
*Choose "Docker" as a Platform*

![Application](images/AWS_EB_3.png)
*Upload Dockerrun.aws.json*

![Configure](images/AWS_EB_4.png)
*Choose "High Availability" and change EC2 instance type*

![Wait](images/AWS_EB_5.png)
*Wait until your application and environment are created*

![Configuration](images/AWS_EB_6.png)
*Choose "Configuration"*

![Load Balancing](images/AWS_EB_7.png)
*Choose "Load Balancing"*

![Session stickiness](images/AWS_EB_8.png)
*Enable session stickiness*

![Set JAVA options](images/AWS_EB_9.png)
*Click Configuration > Software Configuration, then set JAVA_OPTS as "-Xms1024m -Xmx2048m"*