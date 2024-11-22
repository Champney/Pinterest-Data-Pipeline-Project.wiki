## Creating an MSK connector

- Go to the MSK console, select 'Connectors' under the 'MSK Connect' section on the LHS, choose 'Create connector'
- In the list of plugins, select the one you have already created (see [Creating a Custom MSK plugin](https://github.com/Champney/Pinterest-Data-Pipeline-Project/wiki/Creating-a-Custom-MSK-plugin)), then click 'Next'
- Set the connector name and choose the relevant MSK cluster from the list
- In the 'Connector configuration settings':
  ```
  # Same region as bucket and cluster
  s3.region=us-east-1
  flash.size=1
  schema.compatibility=NONE
  tasks.max=3
  
  topics.regex=<YOUR_UUID>.*
  format.class=io.confluent.connect.s3.storage.S3Storage
  key.converter=org.apache.kakfa.connect.storage.StringConverter
  s3.bucket.name = <BUCKET_NAME>
  ```
- Leave the other configurations as their default settings except
  - Change 'Connector Type' to `Provisioned`
  - 'Worker Configuration': Select `Use a custom configuration`, then select `confluent-worker`
  - 'Access permissions': select the relevant IAM role
- Skip the rest of the pages until you reach the page with a 'Create connector' button at the bottom
- Once your connector is up and running, you should be able to visualise it in the 'Connectors' tab