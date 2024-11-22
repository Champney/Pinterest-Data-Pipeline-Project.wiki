This is a necessary prerequisite to enable integration with the MSK cluster

## Step 1: Install Java
- Run the following to install Java from the EC2 instance command line:
   ```
   sudo yum update -y
   sudo yum install -y java-11-openjdk-devel
   ```

## Step 2: Install Kafka
- Ensure that you are installing the same version of Kafka as the one the cluster is running on. In this case, it is `2.12-2.8.1`.
   ```
   wget https:/archive.pache.org/dist/kafka/2.8.1/kafka_2.12-2.8.1.tgz
   tar -xzf kafka_2.12-2.8.1
   ```
