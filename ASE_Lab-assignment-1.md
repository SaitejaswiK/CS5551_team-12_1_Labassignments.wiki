**Class Id: 30**

**Student Id: 16272901**

**Student Name: Koppuravuri Sai Tejaswi**

**Class Id: 35**

**Student Id: 16266971**

**Student Name: Lakshmana Kumar Mettu**
***




**Objective:**

The main aim of this tutorial is to allow user to access application with Social logins (Facebook,Google,Twitter etc.) by using OAuth 2.0 Service. Also to develop a Mashup application using atleast two Web Services.

**API's used:**

Yandex translate API

YouTube API

**Languages/Softwares used:**

WebStorm, HTML, CSS, JavaScript, Angular JS, AJAX, JLint, Bootstrap.

**Application Description:**

Initially this application contains a home page where the user can either login/register.
On clicking Login/Register button the user is redirected to Login page.
![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.37.45%20PM.png)

* In the Login Page the user can either Login or Register(if he is a new User).
* The User can Login by giving UserName and Password from where he will be redirected to Home Page.
* If he is a new user the all the mandatory details under registration form has to be entered to proceed further to Home page.
![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.38.38%20PM.png)

**Oauth Social Logins**

* Apart from the above ways to validate user, he can also redirect to application using Social Logins such as Google and Facebook.
* To do so initially developer account is created for facebook  where a client_id and secret_key will be generated.

* This id's are appended in Facebook API URL which used in implementing social login.

* Also the redirect URL also has to be specified, which is the destination page that is redirected once the user is logged in successfully.

* In the Login Page on clicking Facebook button, the facebook login page will pop-up to the user where he has to enter email id and password for successful login.
![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.39.10%20PM.png)

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.39.26%20PM.png)

**Mashup Application:**

* Once the user is logged in successfully he will be redirected to home page.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.39.41%20PM.png)

* The two API's that are used here to perform Mashup are _Youtube API_ and _Yandex translate API_.
* When the user searches for a keyword in the search bar, user gets the high viewed video based on the number of views by the Youtube API.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.40.19%20PM.png)

* The Yandex translate API translates the given word to a required language selected by the user.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.40.50%20PM.png)

* One additional feature has been added!!
* When the user speaks on a microphone the respective text will be displayed.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.41.31%20PM.png)

* Example is shown here!!

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Screen%20Shot%202018-09-17%20at%206.41.48%20PM.png)

* Along with this About and contact pages are added which redirects to the respective Github pages.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Screen%20Shot%202018-09-24%20at%2012.04.40%20PM.png)

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Screen%20Shot%202018-09-24%20at%2012.05.00%20PM.png)

**The respective code snippets are as follows:**

`<div ng-controller="Translatecontroller">`
    `<div class="row" align="center">`
        `<form action="#">`
            `<input type="text" id="pac-input"  placeholder="Search Videos" class="form-control"><br><br>`
            `<button  class = "btn"><b>Search</b></button><br><br><br><br><br>`
            `<select name="to" id="lang" class="dropdown-content">`
                `<option selected disabled><b>Select Language</b></option></t>`
                `<option value="te">Telugu </option>`
                `<option value="ar">Arabic</option>`
                `<option value="hi">Hindi</option>`
                `<option value="de">German</option>`
                `<option value="es">Spanish</option>`
                `<option value="ja">Japanese</option>`
                `<option value="hu">Hungarian</option>`
                `<option value="mr">Marathi</option>`
            `</select>`
            `<button class="btn" ng-click="translate()" ><b>Translate here</b></button>`
            `<p><h4 ><b><font color="black">TRANSLATED WORD :&nbsp&nbsp{{output}}</b></h4></p>`
            `<h2><a href = "mashup1.html">Additional Feature</a></h2>`

The above code describes the main mashup application where ng-controller directive attaches a controller class to the view. This is a key aspect of how angular supports the principles behind the Model-View-Controller design pattern.The ngClick directive allows you to specify custom behavior when an element is clicked.

`var app=angular.module("Translate",[]);`
`app.controller("Translatecontroller",function ($scope,$http) {`
    `$scope.translate = function () {`
        `var word = document.getElementById('pac-input').value;`
        `var language = document.getElementById('lang').value;`
        `$http.get('https://translate.yandex.net/api/v1.5/tr.json/translate?key=trnsl.1.1.20170911T180133Z.54a4578d96adf730.7837f987d265df0b1d6901bd1c716007498e5bd9&text=' + word + '&lang=' + language).success(function (data) {`
            `console.log(data);`
            `$scope.output = data.text;`

The above code shows the translate.js file which is a javascript file. The Document method getElementById() returns an Element object representing the element whose id property matches the specified string. 
The $http service is a core AngularJS service that facilitates communication with the remote HTTP servers via the browser's XMLHttpRequest object or via JSONP.

**The code is verified using JSLint tool.**

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Capture_JS.PNG)

**Issues has been raised for the project and corresponding issues have been closed when the work is done.**

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Capture_zenhub.PNG)

**The commits for the project in the github!!**

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Commits.PNG)

**The contributions of the team to this project:**

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Capture.PNG)

**The library system class diagram using creately tool:**

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/ASE_Lab1/Documentation/Documentation/Library%20system.PNG)

[Video Link](https://youtu.be/KpNkGw832jw)
