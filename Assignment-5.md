Currently working on refactoring the dev-tools ansible scripts, to factor out the production code for deploying airavata. Will be adding a Jetstream/OpenStack use case for the user to deploy the entire Airavata working components. 
Since the above work has already been done by Eric Coulter, used his repo to make some changes, in terms of using the yml file and encrypting those files using vault, which is a standard accepted by Apache.

# Description of the Issue:

To take the credentials directly from the user for using the jetstream(tacc) for openstack, we can use one of the two methods to source the credentials. The first method is to directly source the .sh file downloaded from the API Access from the dashboard. Which is a crude and often unsafe method because it has all the passwords and open to attacks.

Instead we go with using the cloud.yml file mentioned below, a sample included in the main directory. We need to fill the details using openrc.sh file which we download from the API Access.

However, after filling the values in the clouds.yaml file we need to use vault for securing it. Following are the commands that need to be run, for encrypting the file, we will be using vault by ansible to achieve that. It has to be remembered that encryption can be performed on few sets of file formats like .yml and .json files only.


### Jira for the Issue: 
https://issues.apache.org/jira/browse/AIRAVATA-2575

### Git Push Repository for the code and changes to Eric Coulter's Code:
https://github.com/airavata-courses/MethkupalliVasanth/tree/Assignment-5/airavata-vms