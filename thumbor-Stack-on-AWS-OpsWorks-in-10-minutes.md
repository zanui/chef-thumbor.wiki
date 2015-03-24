The **goal** of this tutorial is to provide an example on how to setup thumbor on AWS OpsWorks and to deliver a full working thumbor instance within 10 minutes. It does not include:

- advanced security measurements (security groups)
- load balancer configuration
- AWS S3 configuration.
- VPC configuration
- SSH key generation

# TL;DR list of steps to execute:

If you're not the picture-kind-of-guy here is a quick break down on steps to go through: 

- Open AWS OpsWorks
- Click button `Add Stack`
- Fill into the form:
  - Name: `thumbor`
  - Default operating system: `Ubuntu 14.04 LTS`
- Click link `Advanced`
- Use custom Chef cookbooks: `Yes`
- Repository URL: https://github.com/zanui/chef-thumbor
- Manage Berkshelf: `Yes`
- Click button `Add Stack`
- Click link `Add a layer`
- Layer type: `Custom`
- Name: `App`
- Short name: `app`
- Click button `Add Layer`
- Click link `Recipes`
- Custom Chef Recipes - Setup: `thumbor::default`
- Click button `Save`
- Click button `Instances`
- Click link `Add an instance`
- Click button `Add Instance`
- Click link `start`

Wait until it's `status` is ready and test it with "`http://Public-Instance-IP/unsafe/300x200/placehold.it/300x120/E8117F/ffffff.jpg`".