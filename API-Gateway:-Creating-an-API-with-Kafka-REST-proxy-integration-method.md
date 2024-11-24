## Creating an API in API Gateway
- From the API Gateway console, select 'APIs' on the LHS and click 'Create API'
- This utility requires a REST API. Click 'Build' on the 'REST API' panel
- Under 'Choose protocol', select 'New API', add a name and description
- For the 'Endpoint Type', select 'Regional'
- You will be redirected to the API's main dashboard, this is where the API will be built from

## Creating a Kafka REST proxy integration method
### Step 1: Create a {proxy+} resource
- From the API dashboard, under 'Resources' on the LHS, click 'Create resource'
- Leave the resource path as '/'
- Switch on the 'Proxy resource' toggle and set the name to '{proxy+}'
- Tick the box to enable CORS and click 'Create resource'
### Step 2: Set up the integration
- Select the {proxy+} resource that has been created and click 'Create method'
- Under 'Method type' select 'ANY'
- Under 'Integration type' select 'HTTP Integration'
- Under 'Endpoint URL' copy and paste the public DNS from the EC2 instance (available in the EC2 console under 'Public IPv4 address')
- Install the Confluent package for the REST proxy on the EC2 client

  From the desired location, run the following on the command line:
  ```
  sudo wget https://packages.confluent.io/archive/7.2/confluent-7.2.0.tar.gz
  tar -xvzf confluent-7.2.0.tar.gz
  ```
- Open the new `confluent-7.2.0` directory
- Edit the `kafka-rest.properties` file and update the following variables:
  ```
  bootstrap.servers = <Bootstrap_Server_String>
  zookeeper.connect = <Plaintext_Apache_Zookeeper_Connection_String>
  ```
  This enables the REST proxy to connect to the MSK cluster
- Back in the kafka directory, edit the `kafka.properties` file and add the following code:
  ```
  client.security.protocol - SASL_SSL
  client.sasl.mechanism = AWS_MSK_IAM
  client.sasl.jaas.config = software.amazon.msk.auth.iam.IAMClientCallbackHandler IAMLoginModule required awsRoleArn= "<EC2 IAM role>"
  client.sasl.client.callback.handles.class=software.amazon.msk.auth.iam.IAMClientCallbackHandler
  ```
- From API Gateway, deploy the API and make a note of the invoke URL

### Step 3: Start the the REST proxy
This is necessary to ensure that messages are consumed in MSK
- Navigate to the `confluent-7.2.0/etc/kafka-rest` directory
- Run the following:
  ```
  kafka-rest.properties
  ```

### To start the proxy
From the confluent `/bin` directory, run:
```
./kafka-rest-start /home/ec2-user/confluent-7.2.0/etc/kafka-rest/kafka-rest.properties
```