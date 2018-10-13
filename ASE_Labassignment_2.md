# Objective: 

**Part-1:** Create an android application with the login and registration activities including a home activity with any of the cloud services.

**Part-2:** Create an ionic application having a main page which consists of a mashup application along with the test cases. 


***

Student Name: Sai Tejaswi Koppuravuri

Class Id: 30

Partner Name: Lakshmana Kumar Mettu

Class ID:35


## Android Application:

This application is regarding the sentiment analysis of a given text. The text can be given using Google voice input.

 * Initially, the user has to login into the application and if the user is the new user, they can register. This information is stored in the firebase account which is a cloud storage.

The data stored is as in screenshots:

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part1_ionic/android%20project.PNG)

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part1_ionic/firebase%20database.PNG)

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part1_ionic/firebase-2.PNG)

* If the user is successfully logged in, they are redirected to the home page where he can give an input, which displays the sentiment of the particular word!!!

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part1_ionic/IMG-20181012-WA0015.jpg)

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part1_ionic/IMG-20181012-WA0012.jpg)

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part1_ionic/IMG-20181012-WA0013.jpg)

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part1_ionic/IMG-20181012-WA0014.jpg)

* Finally the user can logout which redirects to the main login page.

_Android Video has been shot in another mobile as the google voice search will not work when the screen recorder is on!!_

[Android Video](https://drive.google.com/open?id=1suhLu62-mvvcP6Lscc68sVQgZZ2_06sB)

## Ionic Application:

This application is regarding the reviews of product. The user can scan the barcode and then get the reviews of the product and gets the rating of the product.

* Two text fields are created to input username and password. The default credentials are login(tejaswi) and password(tejaswi).On clicking on Sign in button it redirects to home page. On clicking on Register button it redirects to register page. In register page, all user credentials are entered.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part2_ionic/Screenshot_2018-10-12-17-05-04-881_io.ionic.devapp.png)

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part2_ionic/Screenshot_2018-10-12-17-06-12-389_io.ionic.devapp.png)

* Barcode Plugin is included inorder to scan the UPC(Universal Product Code) codes and result and format of the code are displayed.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part2_ionic/Screenshot_2018-10-12-17-06-21-431_io.ionic.devapp.png)

* To get that particular product information, we use product lookup API from Walmart Open API by passing the barcode result as input. The product name and price are displayed.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part2_ionic/Screenshot_2018-10-12-17-06-21-431_io.ionic.devapp.png)

* To display recent review about product, we use reviews API from Walmart Open API by passing the identified Walmart item id as input.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part2_ionic/Screenshot_2018-10-12-17-07-06-868_io.ionic.devapp.png)

* Sentiment analysis on review is shown using uClassify API by passing the review as input.

![](https://github.com/SaitejaswiK/CS5551_team-12_1_Labassignments/blob/master/Lab_assignment_2/Documentation/Part2_ionic/Screenshot_2018-10-12-17-07-19-514_io.ionic.devapp.png)

[Ionic Video](https://drive.google.com/file/d/1nXEFe_yCaAiS3tXChazW-v8-jgIUjy2_/view?usp=sharing)
