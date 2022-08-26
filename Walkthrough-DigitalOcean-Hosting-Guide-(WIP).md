This page is a step-by-step guide for setting up and configuring the entire Team Finder application in DigitalOcean and MongoDB Atlas.

The front end of the website and the database can be hosted for free, so following this guide will let you set up a version of the app for ~$5 USD/month.


# Getting started

- [Create a Github account](https://github.com/join)
  - You'll need this to fork and personalise the Team Finder 
- [Create a DigitalOcean account](https://www.digitalocean.com/)
  - This is the website you'll pay to host your Team Finder app components

## Fork the Team Finder

[Click here to create your own Team Finder fork](https://github.com/GameMakersToolkit/team-finder/fork). This creates a copy of the Team Finder project in your GitHub profile, which you can customise for your project.

Make any changes you want to the UI (see [our quick guide to customising your Team Finder UI](https://github.com/GameMakersToolkit/team-finder/wiki/Customising-the-UI)).

# Creating the apps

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

MongoDB Atlas limits who can access your database by their IP address. After you create your API, you'll need to come back and allow it access to the database.

![image](https://user-images.githubusercontent.com/13312237/186913380-2c810ab2-acdf-4cef-a471-fef4195c2832.png)

Once your database is set up, create your database ready for your API to connect later on:

![image](https://user-images.githubusercontent.com/13312237/186913851-e10eca9d-04e9-408c-be24-310057e31a47.png)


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

We're creating the UI first, so you won't be able to fill in the environment variables for the UI just yet. We'll come back to this step later.

### 3. App Info

This page allows you to rename the app from whatever default DigitalOcean has given it. Give it a useful name, as the domain DigitalOcean will give you is based off of this name.

![image](https://user-images.githubusercontent.com/13312237/185591080-fd75f325-dae9-44c7-bc60-142b83c6a0ad.png)

Ideally you'll set up the nice domain/subdomain to give your Team Finder a nice URL, but if not this DigitalOcean one will be fine - if you're not using your own domain, make sure to include the name of your jam in the app name!

### 4. Review

This page allows you to review all of the changes you've made above. The most important part of this page is that **the monthly cost should be $0.00**.

When you're ready, click 'Create Resources'.

### 5. Take A Note

The first time DigitalOcean builds your apps it'll take a little while to build - it's normal to take up to ~5 minutes. That's nothing to worry about.

When the app has built, you can view your page! Only some of it will work - the login and search parts are broken until we've created the API - but you should see something now! Take a note of the URL of your UI, as you'll need it in a minute.

## Creating the API

### 1. Create App Resource

We provide a Docker image of the API for you to use, to simplify setup slightly. Create a resource from Docker Hub, and use the repository `gamemakerstoolkit/team-finder`:

![image](https://user-images.githubusercontent.com/13312237/186914218-56dded6a-8500-4262-a7f9-2e72b1c45ef5.png)

By default, DigitalOcean will use a more powerful server for Web Service applications, so click 'Edit Plan' and pick a cheaper option:

![image](https://user-images.githubusercontent.com/13312237/185608542-316e6a18-bca8-4f04-b6ab-9ab9d59ab951.png)

Choose the most basic option, you don't need much:

![image](https://user-images.githubusercontent.com/13312237/185608573-ce4967ee-df97-4665-9572-23493db8f1ca.png)

### 2. Environment Variables

TODO

### 3. App Info

The App Info section shows you the setup of your app, including the randomly generated app name ('monkfish-app' in this picture). Click 'Edit' and rename it to something useful like 'team-finder-api':

![image](https://user-images.githubusercontent.com/13312237/186914673-12cc5606-5891-4091-b2a9-5dda69313397.png)

![image](https://user-images.githubusercontent.com/13312237/186914687-e0e87aa5-10f4-435c-9aa3-75cb204ab5b9.png)


### 4. Review

There's no getting around the fact that the API will host money to host. Hopefully $5/month is enough that you/your community can make it work!

![image](https://user-images.githubusercontent.com/13312237/186914837-dde4d615-8f31-45b0-8001-8d2a126903b7.png)

If your monthly cost is higher than this, it's likely that you're on the wrong plan or using a more powerful server - go back to the Create Resource stage to amend this. You really don't need anything more powerful than the basic box, unless you're expecting a _huge_ amount of traffic (and you can always add more power to the machines after you've created them anyway!)

### 5. Take A Note

URL to take back 


# Configuring the apps

TODO