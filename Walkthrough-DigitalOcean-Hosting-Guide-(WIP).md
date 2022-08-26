This page is a step-by-step guide for setting up and configuring the entire Team Finder application in DigitalOcean.

(Other hosting providers are available, this guide uses DigitalOcean as a nice balance between price and simplicity. The entire Team Finder should cost ~$12/month to run using this guide.)

# Getting started

- [Create a Github account](https://github.com/join)
  - You'll need this to fork and personalise the Team Finder 
- [Create a DigitalOcean account](https://www.digitalocean.com/)
  - This is the website you'll pay to host your Team Finder app components

## Fork the Team Finder

[Click here to create your own Team Finder fork](https://github.com/GameMakersToolkit/team-finder/fork). This creates a copy of the Team Finder project in your GitHub profile, which you can customise for your project.

Make any changes you want to the UI (see [our quick guide to customising your Team Finder UI](https://github.com/GameMakersToolkit/team-finder/wiki/Customising-the-UI)).

# Creating the apps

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

![image](https://user-images.githubusercontent.com/13312237/185608175-01ad2e6d-3ead-4f39-9f8e-dbf6e4cb35de.png)

'Edit Plan' to pick a cheaper option:

![image](https://user-images.githubusercontent.com/13312237/185608542-316e6a18-bca8-4f04-b6ab-9ab9d59ab951.png)

Choose the most basic option, you don't need much:

![image](https://user-images.githubusercontent.com/13312237/185608573-ce4967ee-df97-4665-9572-23493db8f1ca.png)



### 2. Environment Variables
### 3. App Info
### 4. Review
### 5. Take A Note

URL to take back 


## Creating the DB

### 1. Create App Resource
### 2. Environment Variables
### 3. App Info
### 4. Review
### 5. Take A Note

URL to take back 

# Configuring the apps

TODO