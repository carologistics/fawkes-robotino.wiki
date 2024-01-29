This guide describes how to setup fawkes-robotino using ansible on Fedora (37).

# Prerequisites
You need a **Fedora installation**. You can find setup instructuions [here](https://docs.fedoraproject.org/en-US/fedora/latest/getting-started/)

### Install ansible
The default Package for ansible does not contain the required modules. Run:
```
dnf install ansible ansible-collection-community-general.noarch
```
This will install the required ansible modules.

### Setup ssh-keys

If you have no ssh-key already you need to generate one by running:
```
ssh-keygen -t rsa -b 4096
```

You need to have access for this repository on your GitHub account and your ssh-key added.
To add your ssh-key to your GitHub account print your public ssh-key with:
```
cat ~/.ssh/id_rsa.pub
```
Copy the ssh-key and add it to your GitHub account [here](https://github.com/settings/keys).


Get the SSH fingerprint from github.com:
```
ssh-keyscan github.com >> ~/.ssh/known_hosts
```

### Run AnsibleRun ansible:
```
ansible-pull -i localhost, -U git@github.com:carologistics/ansible.git -C common/caros_2023_start --skip-tags simulation,gazebo -K simulation-setup.yml
```
This should set up the following:
   * The fawkes-robotino repository in `~/fawkes-robotino`
   * The ROS workspace in `~/catkin_ws`
   * The RefBox in `~/rcll-refbox`
   * The Gazebo RCLL plugins in `~/gazebo-rcll`
   * Bash environment setup in `~/.bashrc` (and `~/.carologistics_bashrc`)

