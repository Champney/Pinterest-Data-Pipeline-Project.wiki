This is a necessary prerequisite to enable integration with the MSK cluster

## Kafka Setup
### Step 1: Install Java
- Run the following to install Java from the EC2 instance command line:
   ```
   sudo yum update -y
   sudo yum install -y java-11-openjdk-devel
   ```

### Step 2: Install Kafka
- Ensure that you are installing the same version of Kafka as the one the cluster is running on. In this case, it is `2.12-2.8.1`.
   ```
   wget https:/archive.pache.org/dist/kafka/2.8.1/kafka_2.12-2.8.1.tgz
   tar -xzf kafka_2.12-2.8.1
   ```
### Step 3: Install IAM MSK authentication package
- in the Kafka folder, open the `libs` directory and run the following
   ```
   wget https://github.com/aws/aws-msk-iam-auth/releases//download/v1.1.5/aws-iam-auth-1.1.5-all.jar
   ```
## Configure EC2 Instance to use AWS IAM cluster for authentication
### Step 1: Assume IAM role
- From the AWS IAM console, select 'Roles' on the LHS
- Select the IAM role that has the relevant permissions for EC2
- Copy the role ARN
- From the 'Trust Relationships' tab, select 'Edit Trust Policy' 
- Next to 'Add a principal' click 'Add'. Select 'IAM Roles' as the Principal Type
- Paste the copied ARN in the 'ARN' field
### Step 2: Configue Kafka client
- Go to the `bin` directory in the Kafka folder
- Create a new file called client.properties
- Write the following assignments in the client.properties file:
  ```
  security.protoocol = SASL_SSL
  sasl.mechanism = AWS_MSK_IAM
  sasl.jaas.config = software.amazon.msk.auth.iam.IAMLoginModule required awsRoleArn="<your-access-role>"
  sasl.client.callback.handler.class = software.amazon.msk.auth.iam.IAMClientCallbackHandler
  ```
- Set the CLASSPATH variable
  - From the EC2 command line again, run the following to open the `.bashrc` file in the nano editor:
  ```
  nano ~/.bashrc
  ```
  - Add  `export CLASSPATH = /home/path/to/kafka/directory/libs/aws-msk-iam-auth-1.1.5-all.jar` to the end of the `bashrc` file
### Create Topics with Kafka
With Kafka correctly configured, you will need to add a topic for each stream of data
- For this data, there are three topics required, `pin`, `geo` and `user` 
- To create a Kafka topic:
  ```
  bin/kafka-topics.sh --create --topic <topic_name> --partitions 1 --replication-factor 1 --bootstrap-server localhost:9092
  ```