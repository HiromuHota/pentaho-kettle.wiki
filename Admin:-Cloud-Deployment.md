# Cloud Deployment

## Overview

This guide will give you an example of how to deploy webSpoon to the cloud with the following requirements.

- Deploy webSpoon to the cloud
- Deploy webSpoon with plugins
- Auto-scale and load-balance

## How to deploy

To easily satisfy the requirements, this example uses the Docker image with the plugins and deploys it to AWS Elastic Beanstalk.

These are the rough steps using the new Amazon Configuration Interface:


1. Head to the [AWS Console](https://aws.amazon.com/elasticbeanstalk/) and sign into the console. Choose **Beanstalk** from the main menu. Then click **Get Started** or **Create New Application**:

  ![Get started](images/AWS_EB_1.png)

2. In the **Choose Environment** dialog pick **Web server environment**.

3. In the **Platform** section, choose *Multi-container Docker* as a **Preconfigured platform**.

  ![Platform](images/AWS_EB_2.png)

4. In the **Application code** section, tick **Upload your code** and choose [Dockerrun.aws.json](https://raw.githubusercontent.com/HiromuHota/webspoon-docker/master/Dockerrun.aws.json) as an **Application code** - contents copied below for convenience:

  ```json
  {
  "AWSEBDockerrunVersion": 2,
  "containerDefinitions":
    [
      {
        "name": "webSpoon",
        "image": "hiromuhota/webspoon:latest-full",
        "essential": true,
        "memory": 1920,
        "environment": [
          {
            "name": "JAVA_OPTS",
            "value": "-Xms1024m -Xmx1920m"
          }
        ],
        "portMappings": [
          {
            "hostPort": 80,
            "containerPort": 8080
          }
        ]
      }
    ]
  }
  ```

  ![Application](images/AWS_EB_3.png)

5. Click **Configure more options** instead of **Create application**.
6. On the next screen under **Configuration presets** you have two options. If you just want to run the container on one node choose **Custom Configuration**, otherwise choose **High Availability**.

  ![Configure](images/AWS_EB_4.png)

7. On the same page, **change EC2 instance type** from `t2.micro` to `t2.small` or an instance type with **2GB+ memory**.
8. Click **Create Environment**. Wait until your application and environment are created, which will take a few minutes:

  ![Wait](images/AWS_EB_5.png)

9. **High Availability option only:** The screen will look like this one the environment is ready. Click on **Configuration** in side panel.

  ![Configuration](images/AWS_EB_6.png)

10. **High Availability option only:**  Scroll down to find the **Load Balancing** section and click on the wheel icon:

  ![Load Balancing](images/AWS_EB_7.png)

11. **High Availability option only:** On the following screen enable **session stickiness**:

  ![Session stickiness](images/AWS_EB_8.png)

12. You can access the **Spoon Web Interface** via this URL:

  ```
  http://<your-beanstalk-app-url>.com:8080/spoon/spoon
  ```

  Your Beanstalk App URL is shown on the **AWS Beanstalk** application overview page.