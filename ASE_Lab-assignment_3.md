# Objective :
 
**To create an application using mean stack having**

**1)Login and register pages**

**2)Mongo db**

**3)Home page**

**4)Node module related to project**

**5)Good UI**

**Submitted by:**

_Sai Tejaswi Koppuravuri - 30_

_Lakshmana Kumar Mettu - 35_

**1. Login and Register Pages**

Create a login page for the existing user. When user login details are entered into html page and on click submit, app.get() is used to connect to mongodb using connect. Then the credentials are validated with those present in the collection of mongo db. On successful validation user is directed to home page.

For a new user, a register page is created. The details of the new user are stored into mongo db collection using the app.post() where connection to Db is made and InsertOne() is used to add the details.

Once the user is registered, he is redirected to login page. Now login with the previously created user as shown below.

In order to install mongo db dependency, go to project directory and give the below command

npm install mongodb --save

We are using mongo db to store, retrieve the user data. user credentials are stored in the mlab doc as shown below

Along with this the users are given an option of update and delete even.

Here the requirement is to use any node modules that is relevant to the project work. So we are using google-charts node modules. Users can also use any of the other node modules for charts available at https://www.npmjs.com/package/

Home page itself includes the built google chart - here a pie chart as shown below
