# Introduction
SSH keys in our environment are managed by project-wide SSH key management. This is
preferred because it eases the administrative load of deploying and generating SSH
keys across our environment. This also allows our team to use any SSH application
they want and not just gcloud.

## Project Wide Metadata
The metadata section can be found by clicking the __Console Menu Icon > Compute Engine > Metadata__
![Getting to metadata page][metadata1]

Once on the metadata page, click __SSH Keys__ tab to go to the SSH key section.
This is where you will add in your own SSH key.  
![SSH key overview][ssh1]

## Steps to add SSH Keys
1. Generate a private/public key pair on your workstation using the `ssh-keygen`
command.
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/[KEY_FILENAME] -C [USERNAME]
```
  * [KEY_FILENAME] is the name that you want to use for your SSH key files. For example, a filename of my-ssh-key generates a private key file named my-ssh-key and a public key file named my-ssh-key.pub.
  * [USERNAME] is the user for whom you will apply this SSH key.

2. View the contents of the key
```bash
cat ~/.ssh/[KEY_FILENAME].pub
```
3. Copy the .pub file contents to your clipboard.
4. Log into Google Cloud and navigate to __Compute Engine > Metadata > SSH Keys__
5. Click the __Edit__ button then click + Add Item and paste the public key contents into the field. Save your changes.
![Add item][ssh2]
6. SSH into the SSH bastion/jumpbox to verify that it works.

> We are now able to SSH into the bastion, but what about SSHing into the other instances?
Since we aren't SSHing directly into them from our private machines we will need
to generate a new key pair and share it with the instances.
We can add the SSH key to the metadata like we did with the previous key
which will allow us to SSH into all the instances using the newly generated key.

## Using different keys to SSH
What does this mean? Say you generated 2 keys on your machine and you want to use
a specific one to connect to the bastion. You can add/alter your SSH config file.
This also has the added benefit of allowing you to give the connection a name meaning
you can connect using the given name instead of the ip address.

```
sudo vi ~/.ssh/config
```
Now we will add the following lines
```
Host host1
  HostName [HOSTNAME_OR_IP]
  IdentityFile ~/.ssh/[KEY_FILENAME]

Host host2
  HostName [HOSTNAME_OR_IP]
  User [SPECIFIC_USER]
  IdentityFile ~/.ssh/[KEY_FILENAME]
```
> Notice we don't use the public file but the private

You can now SSH into the different hosts
```
ssh host1
ssh host2
```

## Links
[Managing SSH Keys in Metadata - Google Page][link1]




[metadata1]: images/metadata1.PNG "getting to metadata page"
[ssh1]: images/ssh1.PNG "Overview of project wide SSH keys"
[ssh2]: images/ssh2.PNG "Add item button and Save"

[link1]: https://cloud.google.com/compute/docs/instances/adding-removing-ssh-keys
