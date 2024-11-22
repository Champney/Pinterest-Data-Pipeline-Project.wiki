## Creating a custom MSK plugin
One part of a plugin-connector pair, a custom MSK plugin is useful when planning on _automatically storing_ data that passes through the cluster; in this case, into an S3 bucket.

### Step 1
- Identify the bucket name from the S3 console and make a note of it

### Step 2: Download Confluent.io
- On the EC2 client, install the Confluent.io Amazon S3 connector
- At the time of writing, the Confluent website would not allow specific versions to be downloaded using the command line, and since this particular EC2 instance does not have a GUI, it was necessary to transfer to the EC2 instance using _secure copy_. This is done by first downloading the software locally and then running the following (for copying `confluentinc-kafka-connect-s3-10.0.3.zip` from the current directory):
  ```
  scp -i "<key-pair-name>.pem" "confluentinc-kafka-connect-s3-10.0.3.zip" ec2-user@ec2-54-91-77-17.compute-1.amazonaws.com:home/ec2-user/kafka-connect-s3
  ```
- Once the `.zip` file is in your EC2 instance, run:
  ```
  unzip confluentinc-kafka-connect-s3-10.0.3.zip
  ```
- Now Confluent.io is on the EC2 instance, it can be copied to the S3 bucket:
  ```
  aws s3 cp ./confluentinc-kafka-connect-s3-10.0.3.zip s3://<s3-bucket-name>/kafka-connect-s3
  ```
  Check the S3 bucket, there should be a new file called `kafka-connect-s3`
## Step 3: Create the connector
- Open the MSK console, select 'Custom plugins' under the 'MSK Connect' section on the LHS
- Select 'Create custom plugin'
- Select the relevant S3 bucket from the list
- The custom plugin is created, make a note of the name