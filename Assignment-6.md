# Update to Ansible scripts in dev-tools

In extension to the previous Assignment, hoping to make changes to Ansible Scripts, currently the Ansible scripts only install roles on centos systems, however, as a part of this Assignment, I am extending the roles to be installed on debian based system(Ubuntu) as well. So made changes to the roles, by making installation relevant to that as of on a Ubuntu based system. 

In order to achieve the above I have identified some of the roles in which I made these changes. However, I haven't completely checked all the roles if the necessary changes have to be made. Will do the same in the future.

Currently,
1. Zookeeper, however, this doesnt seem to depend on the version. Hence no changes were made.
2. RabbitMQ


These are the two services which I have identified on the which the above changes can be applied. Will upload the code, making a fork from the dev-tools/ansible and make relevant changes for the above required.

**Jira: https://issues.apache.org/jira/browse/AIRAVATA-2609**

**Code Pull Request: https://github.com/MethkupalliVasanth/airavata/pull/1**

Currently, yet to push the changes in code. Will do so, changes can be observed in the above link.