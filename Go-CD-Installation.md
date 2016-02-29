## Server
### Preparing the Virtual Machine
First, launch an EC2 t2.micro instance provisioned with [Amazon Linux AMI](https://aws.amazon.com/marketplace/pp/B00CIYTQTC) and SSH into it.

TODO: Ensure security policies are correct and document those.

**git** - required to poll our remote repositories for changes.
```
yum install git
```

**httpd-tools** - includes required `htpasswd` utility for user account generation
```
yum install httpd-tools
```

### Installing the Go Server
Follow these [installation instructions](https://www.go.cd/documentation/user/15.3.0/installation/install/server/linux.html#rpm-based-distributions-ie-redhat-centos-fedora).

### Setting up User Accounts
Using the `htpasswd` utility, we will create a password file. The first time we create a user account, we must tell `htpasswd` to create a new file with the `-c` flag. We specify SHA1 encryption with the `-s` flag every time.
```
# First run creates the file
sudo htpasswd -c -s /etc/go/passwd where@admin

# Second run, we append to the already created file
sudo htpasswd -s /etc/go/passwd where@team
```
Once the user accounts have been defined, the permissions of the htpasswd file must be modified to work with the server. It must be owned by go, and read-only.
```
sudo chown go /etc/go/passwd
sudo chmod 400 /etc/go/passwd
```
Finally, you may point the [server to the password file](https://www.go.cd/documentation/user/15.3.0/configuration/dev_authentication.html#file-based-authentication).

## Agents
Follow the [official documentation](https://www.go.cd/documentation/user/current/installation/installing_go_agent.html) for setting up Go CD agents. Provision as required. Consider having an agent provisioned identical to each application environment.

Don't forget to edit the configuration to point the agent at the server. 