* The application is using SQLite, it's not installed by the default in AWS, so it must be installed directly in the EC2 instance using SSH.

* Environment variables are setup thinking in a Elastic Beanstalk application, so they must be changed in the local environment and properly set in the Elastic Beanstalk configurations.