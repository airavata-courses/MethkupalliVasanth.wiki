Terraform relevance and Importance to the current Airavata Installation:

Looking in a distributed systems point of view, Ansible and Terraform play a major role in devops part of any application. Examining the pros and cons on various parameters relevant to the organization's need and practices is essential part in zeroing the use of a particular application.

Some of the major uses of Terraform have been discussed in the previous Assignment, a comprehensive and detailed look at the software's use cases and its relevance has been observed and noted in this week's Assignment. 

Objectives :

1) Observe and understand what all ansible is doing, and try to examine, how Terraform can be a better/not better fit.-Done

2) Write Use cases which supplement current working Ansible scripts to deploy and enable Airavata components.-Under Progress

Going deep into comparing both the tools, I tried to capture the changes and use cases on certain constraints.

i) Configuration Management vs Orchestration: 

Various tools like Ansible, chef, puppet are more of a configuration management tools, which basically install the softwares and required dependencies, given a raw server image. That said, the configuration management tools can also extend into orchestration, by provisioning a bunch of servers. A sample, use case, where Docker can be used to create images, containers(which contain the respective softwares and its relevant versions), along with that using an Orchestration tool like Terraform can come in mighty useful.

ii) Mutable vs Immutable Infrastructure:

Chef, puppet, Ansible and salt stack are typically default to a mutable infrastructure paradigm, where new versions of softwares installed on the existing servers can be updated. This however, comes with a catch that though updates can be made to servers they may not be consistent with other servers, which in turn might lead to more errors. However in the case of Immutable Infrastructure Paradigm, Docker+Terraform can be more relevant when the softwares need not be updated and the docker images can be used for running all our tasks and computations.

iii) Procedural vs Declarative Language:

Ansible is more of a procedural language, where it follows a fixed pattern to run certain code and configuration, whereas Terraform is more of a declarative language. The following difference can be illustrated by the following example, suppose we have created 10 server images using Ansible and Terraform, in order to increase the number of images to 15. In the case of Ansible, we need to create separate configuration to deploy the 5 extra images, for this we need to find the configuration files necessary for that and perform the operation accordingly. Whereas, in the case of Terraform, since a state file is generated for the server images generation, changing it, will just increase the number of servers to 15.

With the above pros and cons examined between the two softwares which might come in useful when examining with respect to the use cases of Airavata. We would like to look and present the glaring issues which might not prove it a valuable replacement for Ansible at the moment.

Issues:

1. One major problem is how it manages the state information, while using version controlling, having a consistent state always is necessary.

2. While storing the sensitive information in state files, which usually happens no proper encryption scheme is presented to the user for overcoming this error, its still an open issue on all the bug issues.

3. Since, its relatively new, first release in 2014, its development and adoption is still in its nascent stage and might come in useful later when docker+terraform can probably act as a complete solution in both configuration and orchestration of resources.


 

