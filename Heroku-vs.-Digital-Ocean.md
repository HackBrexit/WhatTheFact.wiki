This page looks to compile all research done by team members into the cloud computing services [DigitalOcean](https://www.digitalocean.com/) and [Heroku](https://www.heroku.com/). The primary purpose of this is for the team as a whole to make a decision as to which service to use.

##Heroku

Heroku is a Platform as a Service (PaaS). This means that with a Heroku account, we get a server _and_ the guys at Heroku have created a platform for use with that server. This means that our API will sit on a computer which is permanently on and accessible (the server), and in order to setup, interact, maintain and deploy with it, we will use the Heroku platform as a tool. Crucially, this platform makes use of software which the guys at Heroku have already chosen.

##DigitalOcean

DigitalOcean is Infrastructure as a Service (IaaS). A DigitalOcean account therefore gives us a server. Again this means our API will sit on a computer that is permanently on (this time provided by DigitalOcean), but in order to setup, interact, maintain and deploy code to it, we will need to decide upon and make use of other software.

##+ves of Each

The following table is taken from the [stackshare discussion: DigitalOcean vs Heroku](https://stackshare.io/stackups/digitalocean-vs-heroku):

|Heroku                          |DigitalOcean            |
|:-------------------------------|-----------------------:|
|Easy to deploy to               |Great value for money   |
|Free for side projects          |Fast setup              |
|Simple to scaling               |Simple dashboard        |
|Huge timesaver                  |Good pricing            |
|Low Devops skills required      |SQL Server Data Services|
|Easy to setup                   |Nice eser experience    |
|Add ons available for everything|Easy configuration      |
|Better for startups             |Great documentation     |
|Beginner friendly               |SSH access              |
|Low learning curve              |Great community         |

##Entry Level Costs

To appreciate the costs of each service, there is a small amount of understanding required:

>Heroku makes use of 'Dynos', each one provides us with a single 'container', whilst using DigitalOcean would allow us to set up our own 'virtual machine'.

If you want to understand more about this, [This Medium blog-post](https://medium.freecodecamp.com/a-beginner-friendly-introduction-to-containers-vms-and-docker-79a9e3e119b#.xn70obq3s) helped me a lot, but it shouldn't be necessary.

The key piece of understanding needed is:

>Containers have limited RAM, this means there is a limit to the amount of processes which can be run at any single time.

###Heroku's costs

+ $7 per dyno/month.
+ Each dyno is effectively a container providing 512MB of RAM.
+ A rough estimation would be that the single container would allow for 50 users to access the API at any one time.
+ We can easily add new dyno's but the cost will increase pretty fast.

###DigitalOcean's costs

+ $5 per month.
+ We could make use of around 20 containers with that plan.
+ Maintenance would be required for each container and adding them requires additional setup. 

