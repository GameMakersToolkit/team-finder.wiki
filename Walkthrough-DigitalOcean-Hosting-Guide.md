This page is a step-by-step guide for setting up and configuring the entire Team Finder application in DigitalOcean and MongoDB Atlas.

The front end of the website and the database can be hosted for free, so following this guide will let you set up a version of the app for ~$5 USD/month.


# Getting started

- [Create a Github account](https://github.com/join)
  - You'll need this to fork and personalise the Team Finder 
- [Create a DigitalOcean account](https://www.digitalocean.com/)
  - This is the website you'll pay to host your Team Finder app components
- [Create a Discord Application](https://discord.com/developers/applications)
  - Your application is what the 'Login with Discord' logic uses
- [Fork the Team Finder project](https://github.com/GameMakersToolkit/team-finder/fork)
  - This creates a copy of the Team Finder project in your GitHub profile, which you can customise for your project.
  - Make any changes you want to the UI (see [our quick guide to customising your Team Finder UI](https://github.com/GameMakersToolkit/team-finder/wiki/Customising-the-UI)).

# Creating the Discord Application

1. Click this link to [Create a new Discord Application](https://discord.com/developers/applications). 
1. Under the `OAuth2` section in the sidebar, copy the client ID and client secret.
  - We'll need these values later when setting up the API
1. Make a note of the 'Redirects' section on this page - we'll come back to it after we've created the API

# Creating the Team Finder Components

## Creating the DB

### Create MongoDB Cluster

To create a *free* MongoDB database you can use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register). 

Sign up to the website, and create a cluster on their free tier - in the pictures below, called 'shared':

![image](https://user-images.githubusercontent.com/13312237/186912340-ab898489-2624-4042-8cac-4bbb21aa0c53.png)

The cloud provider won't make an enormous difference, but the closer geographically your apps are hosted together (and to the users), the faster the site will run.

![image](https://user-images.githubusercontent.com/13312237/186912364-11bd9e81-fe5f-4ab9-949a-c1cffcdf5f17.png)

The lowest cluster tier MongoDB Atlas offers is the free 'M0 Sandbox', which runs with fairly minimal hardware. Luckily, the Team Finder is a very lightweight application, so this shouldn't have any real impact on your website.

![image](https://user-images.githubusercontent.com/13312237/186912704-741051b4-65e3-48d0-94d4-77ab1dcc1366.png)

Just make sure to confirm you're paying for the free tier when you click 'Create Cluster'!

![image](https://user-images.githubusercontent.com/13312237/186912783-df368b8c-49b6-4b9a-8e90-4f3cfc318407.png)

### Configuring The Cluster
You'll need to create a database and user - MongoDB Atlas will guide you through this. For simplicity, use a username/password to login. Make sure you take a note of these, as you'll need them later!

MongoDB Atlas limits who can access your database by their IP address. DigitalOcean doesn't give you a single IP address for your apps, because they can change without warning.

However, you can whitelist a larger block of IP addresses in order to try and limit your access to allow all DigitalOcean apps to access your database, without opening your database to the world. **This isn't a concrete solution, please contact the author of this page if this does not work for you.**

Set your allowed IP address range to the CIDR `104.16.0.0/16` - if this doesn't work, try `104.0.0.0/8` instead. Ideally we don't want to allow access to any IP address, as this will make your database more vulnerable to outside attack.

![image](https://user-images.githubusercontent.com/13312237/186925712-1e8c2803-a852-4380-a917-44a905d91e89.png)

Once your database is set up, create your database ready for your API to connect later on:

![image](https://user-images.githubusercontent.com/13312237/186913851-e10eca9d-04e9-408c-be24-310057e31a47.png)

### Take A Note

We need to get the connection URL for the database. Find your database, and click 'Connect':

<img width="777" alt="image" src="https://user-images.githubusercontent.com/13312237/186915562-b9488eda-ec8c-4f2a-b3b2-3d2c98ac80f3.png">

Choose 'Connect your application', and set the settings to `Java` and whatever the latest version is:

<img width="767" alt="image" src="https://user-images.githubusercontent.com/13312237/186915718-8b9fb270-cb34-4e79-a00e-a85ce1ab76e2.png">

Copy this value somewhere - once you've set the username and password for your DB user, this is your `DATABASE_URL` which you'll need later.


## Creating the API

### 1. Create App Resource

We provide a Docker image of the API for you to use, to simplify setup slightly. Create a resource from Docker Hub, and use the repository `gamemakerstoolkit/team-finder`:

![image](https://user-images.githubusercontent.com/13312237/186914218-56dded6a-8500-4262-a7f9-2e72b1c45ef5.png)

By default, DigitalOcean will use a more powerful server for Web Service applications, so click 'Edit Plan' and pick a cheaper option:

![image](https://user-images.githubusercontent.com/13312237/185608542-316e6a18-bca8-4f04-b6ab-9ab9d59ab951.png)

Choose the most basic option, you don't need much:

![image](https://user-images.githubusercontent.com/13312237/185608573-ce4967ee-df97-4665-9572-23493db8f1ca.png)

### 2. Environment Variables

Go to your App Settings to add the environment variables for the API. You won't know all of them for now, so for the API and UI URLs we're going to put in a dummy value which we'll change later.

You'll need to add:

```
API_URL=http://api.example.com
UI_URL=http://ui.example.com
DATABASE_URL=mongodb+srv://...
ADMIN_DISCORD_IDS=comma-separated-list-id-discord-ids
DISCORD_CLIENT_ID=your-discord-app-client-id
DISCORD_CLIENT_SECRET=your-discord-app-client-secret
```

### 3. App Info

The App Info section shows you the setup of your app, including the randomly generated app name ('monkfish-app' in this picture). Click 'Edit' and rename it to something useful like 'team-finder-api':

![image](https://user-images.githubusercontent.com/13312237/186914673-12cc5606-5891-4091-b2a9-5dda69313397.png)

![image](https://user-images.githubusercontent.com/13312237/186914687-e0e87aa5-10f4-435c-9aa3-75cb204ab5b9.png)


### 4. Review

There's no getting around the fact that the API will host money to host. Hopefully $5/month is enough that you/your community can make it work!

![image](https://user-images.githubusercontent.com/13312237/186914837-dde4d615-8f31-45b0-8001-8d2a126903b7.png)

If your monthly cost is higher than this, it's likely that you're on the wrong plan or using a more powerful server - go back to the Create Resource stage to amend this. You really don't need anything more powerful than the basic box, unless you're expecting a _huge_ amount of traffic (and you can always add more power to the machines after you've created them anyway!)

### 5. Take A Note

Once the app has finished building, you'll get a URL for the API along the lines of `https://team-finder-api-akf001.ondigitalocean.app`. Go back to the environment variables and update the `API_URL` with this value.

Secondly, you need the allowlist the IP address of your API in your database, in order for the API to be allowed to connect. Using your domain, open a terminal and run the following command:

```
ping your-team-finder-domain.ondigitalocean.app
```

You'll see something like `64 bytes from x.y.z.wL icmp_seq=...` - the four numbers are the IP address of your API. Copy this, and go back to MongoDB Atlas to update the allowed IP addresses under 'Network Access'.

Finally, go back to your Discord Application page and add `https://your-team-finder-domain.ondigitalocean.app/callback` to the OAuth2 redirects section - this is what allows your users to login with your website.

## Creating the UI

### 1. Create App Resource
Navigate to the 'Apps' section in the sidebar, and click the 'Create'. You should see a screen like this:

![image](https://user-images.githubusercontent.com/13312237/185589485-0d550d7e-c05c-4236-abeb-ed804697bf9f.png)

Fill in the details as above - **the source directory of `/ui` is important!**

(If you can't see your Team Finder fork in the **Repository** drop down, click the 'Edit Your GitHub Permissions' link and follow the instructions on the website.)

Click Next.

You'll now see a review screen like this: 
![image](https://user-images.githubusercontent.com/13312237/185589943-502a6e32-a1e5-4c2d-a0e0-3865035b1fab.png)

**The default application type costs money to run - we need to change this to be a free static site!** Click the pencil icon (middle-right of the screenshot above) to edit the app type.

The Edit view will have a section called 'Resource Type' (pictured below):

![image](https://user-images.githubusercontent.com/13312237/185590193-f6c5fda4-7c22-4514-9448-116877b7a44b.png)

Click 'Edit' and change the Resource Type to Static Site:

![image](https://user-images.githubusercontent.com/13312237/185590255-5bbda581-fd43-470c-a37b-ad03e387e807.png)

All the other defaults will be absolutely fine, so you can leave them alone. Your resource should look something like this:

![image](https://user-images.githubusercontent.com/13312237/185590370-378352d3-8d23-4be6-ae16-adf7f5d07b2f.png)

Click 'Back' and progress to the next step.


### 2. Environment Variables

Go to your App Settings to add the environment variables for the UI. You'll need to add:

```
VITE_API_URL=https://team-finder-api-url-from-above.ondigitalocean.app
VITE_DISCORD_NAME='Your Discord Community Name'
VITE_DISCORD_INVITE_URL=https://discord.gg/your-discord-invite-url
VITE_JAM_NAME='Name Of Your Game Jam'
VITE_JAM_URL=https://itch.io/jam/...
```

### 3. App Info

This page allows you to rename the app from whatever default DigitalOcean has given it. Give it a useful name, as the domain DigitalOcean will give you is based off of this name.

![image](https://user-images.githubusercontent.com/13312237/185591080-fd75f325-dae9-44c7-bc60-142b83c6a0ad.png)

Ideally you'll set up the nice domain/subdomain to give your Team Finder a nice URL, but if not this DigitalOcean one will be fine - if you're not using your own domain, make sure to include the name of your jam in the app name!

### 4. Review

This page allows you to review all of the changes you've made above. The most important part of this page is that **the monthly cost should be $0.00**.

When you're ready, click 'Create Resources'.

### 5. Take A Note

The first time DigitalOcean builds your apps it'll take a little while to build - it's normal to take up to ~5 minutes. That's nothing to worry about.

When the app has built, you can view your page! You'll have another `https://some-nonsense-here.ondigitalocean.app` URL for your UI, like the API did. Go back to the API and update the value of `UI_URL` to this new value!
