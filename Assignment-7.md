# Assignment 7 update to Ansible scripts in dev-tools

In extension to the previous Assignment, hoping to make changes to Ansible Scripts so as to look for the roles/services in the target vms which have been pre-installed so as to avoid re installing the services. 

In order to achieve the above I have identified some of the roles in which these kinds of checks can be performed before we proceed to the installation. However, in lieu with Assignment-6, I have made these checks with debian based systems. Hence this might work only for Ubuntu.

Currently,
1. Zookeeper
2. RabbitMQ


These are the two services which I have identified on the which the above changes can be applied. Will upload the code, making a fork from the dev-tools/ansible and make relevant changes for the above required.

**Jira: https://issues.apache.org/jira/browse/AIRAVATA-2602**

**Code Pull Request: https://github.com/MethkupalliVasanth/airavata/tree/master/dev-tools/ansible**

Currently, yet to push the changes in code. Will do so, changes can be observed in the above link.