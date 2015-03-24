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

# Steps with Screenshots

1. Open AWS OpsWorks
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/1-open-opsworks.png)
2. Add Stack
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/2-add-stack.png)
3. Fill in stack form details
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/3-fill-stack-form.png)
4. Add layer
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/4-add-layer.png)
5. Fill in layer form details
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/5-fill-layer-form.png)
6. Click "Recipes"
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/6-layer-recipes.png)
7. Add thumbor recipe to `setup` step
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/7-layer-recipes-form.png)
8. Click `Add an instance`
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/8-add-instance.png)
9. Fill in instance form details
   
   ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/9-add-instance-form.png)
10. Start the instance from the instance list
    
    ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/10-instance-list.png)
11. Wait until it's provisioned.
    
    ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/11-start-instance.png)
12. Test your instance with "`http://Public-Instance-IP/unsafe/300x200/placehold.it/300x120/E8117F/ffffff.jpg`"
    
    ![](https://raw.githubusercontent.com/zanui/chef-thumbor/master/docs/thumbor-Stack-on-AWS-OpsWorks-in-10-minutes/12-test-instance.png)