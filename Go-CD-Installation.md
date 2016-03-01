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

# Second and third runs, we append to the already created file
sudo htpasswd -s /etc/go/passwd where@team

# For slack hook integrations
sudo htpasswd -s /etc/go/passwd where@slack
```
Once the user accounts have been defined, the permissions of the htpasswd file must be modified to work with the server. It must be owned by go, and read-only.
```
sudo chown go /etc/go/passwd
sudo chmod 400 /etc/go/passwd
```
Finally, you may point the [server to the password file](https://www.go.cd/documentation/user/15.3.0/configuration/dev_authentication.html#file-based-authentication).

### Slack Notifications
Change into the Go CD plugins directory
```
cd /var/lib/go-server/plugins/external
```
Download the latest release of [ashwanthkumar/gocd-slack-build-notifier](https://github.com/ashwanthkumar/gocd-slack-build-notifier).
```
wget https://github.com/ashwanthkumar/gocd-slack-build-notifier/releases/download/v1.1.2/gocd-slack-notifier-1.1.2.jar
```
Logged in as the go user, create configuration in `/var/go`.
```
sudo su - go
cd /var/go
touch go_notify.conf
```
Use the default configuration, using the ip address of the EC2 instance in the server parameter and the configured slack webhook.
```
gocd.slack {
  login = "someuser"
  password = "somepassword"
  server-host = "http://<EC2 ip>:8153/"
  webhookUrl = "https://hooks.slack.com/services/...."

  # optional fields
  channel = "#build"
  slackDisplayName = "gocd-slack-bot"
  slackUserIconURL = "http://example.com/slack-bot.png"
}
```

## Agents
Follow the [official documentation](https://www.go.cd/documentation/user/current/installation/installing_go_agent.html) for setting up Go CD agents. Provision as required. Consider having an agent provisioned identical to each application environment.

Don't forget to edit the configuration to point the agent at the server. 