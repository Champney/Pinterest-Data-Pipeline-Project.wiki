### A Key Pair file is a .pem file created locally that will be used to connect to the EC2 instance 
## Creating the Key Pair file
### Step 1

- In the AWS email containing login credentials, there should be a KeyPairID value
- Use this to find the specific KeyPair that is associated with the EC2 instance
- Select this key pair and in the 'Value' field select 'Show'
- Copy the entire text including the BEGIN and END headers
- Create a local .pem file

  ```
  touch placeholder.pem
  ```
- Paste the copied text into the body of the .pem file

### Step 2

- In the AWS EC2 console, identify the EC2 instance associated with your UserID.
- Select this instance, under 'Details', make a note of the 'Key Pair Name'
- Save the previously created .pem file with the key pair name with the following format

  `<key_pair_name>.pem`

## Connecting to the EC2 instance

With the Key Pair file created, you can now connect to the EC2 instance
- In the EC2 console, under 'Instances', select your instance and click 'Connect' at the top
- You will be directed to the 'Connect to an instance' page. Select the 'SSH client' tab
- These are instructions for connecting to the EC2 instance from an SSH client that can be executed from within the same directory as the Key Pair file

```
ssh -i "<key-pair-name>.pem" ec2-user@ec2-54-91-77-17.compute-1.amazonaws.com'
```

   _I found it helpful to add this together with a `cd` command as an alias to my ~./bashrc file_

- You should now have access to your EC2 command line
