Evaluate Terraform to supplement current Ansible scripts

Currently looking at the implementation presented here.

https://github.com/airavata-courses/spring17-devops/wiki/code-structure-and-build-Instructions

Jira for the task:

https://issues.apache.org/jira/browse/AIRAVATA-2529

Also a sub-task has been created for the next Assignment. Assignment-4.

It is observed that Terraform performs orchestration on AWS with the credentials, currently proposing to work on Jetstream cloud in the same mentioned in the above link. 

Would like to confirm more on the direction before implementing it.

Brainstorming and Sample Scripts Observations:


Terraform: Often confused as a replacement to Ansible for versioning the infrastructure in a safe and efficient manner. It is more of an addition to the ansible scripts, to run and deploy on the cloud. The configuration files help create an execution plan to do till it reaches the desired state. 

However, terraform though having use cases similar to that of ansible+aws, is better preferred for the fact that the aws plugin can only be used to versioning infrastructure on AWS, while terraform can do on multiple clouds simultaneously, by describing the providers and its respective resources. In the sense, its more elegant to do a lot of tasks in a seamless manner. Documentation has been provided how to provision the code on various providers.

> https://www.terraform.io/docs/providers/index.html


# My Work:

Made changes to the Terraform scripts to interact with the Openstack UI, for provisioning the VM and its desired properties. Changed security group settings to open more ports for next phase of my work, where ansible scripts can be run and we need not worry about the security group settings.


Before running the scripts, make sure that opencli has been setup and enabled on the host machine.

Git clone the below repository

https://github.com/airavata-courses/MethkupalliVasanth/tree/Assignment-3


By using the two commands mentioned below we can create instances on the cloud with the desired properties, which can be modified :

> terraform apply

> terraform plan

Also, we need to make sure we have the right credentials to openstack to access the cloud. As suggested by Anuj and general practices, left the auth and user fields empty.

Looked at the below mentioned link to understand the port numbers to open for the security group settings to be modified. Also, looked at the ansible scripts developed under the dev branch for this.

> https://gist.github.com/nachivpn/55473f06164b28590f63

# Future Work(Assignment-4):

Would like to write terraform scripts which can be used as Infrastructure Provisioning on various clouds along with ansible. After doing that, we can 