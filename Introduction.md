## Introduction

The sign app is meant for people that want to learn a sign language. With the app the user can learn signs by watching a video of the sign.
This app is meant as a publicly available interface for the [Signbank](https://signbank.cls.ru.nl/) video's with the addition to of lists of words that the user can learn and take a test to see if they have learnt all the different signs.

The backend uses Django 4.1 with python 3.10 and the app is developed with Flutter and is targets Android and IOS phones.
The signs are taken from the Signbank which is connects with the app through a restful API.

This document focuses on the design of the Sign app to give a better understanding of how all the different components work and how the communicate with each other.
It should also give some insight into the functionality of the application and its constraints. Which in turn should highlight some of the made decisions based on these attributes.

This document makes use of the [C4 models](https://c4model.com/) and other diagrams to show the full scope of the application.


&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Back to home](https://github.com/Signbank/sign-app/wiki/Home) 
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Next page](https://github.com/Signbank/sign-app/wiki/Requirements)
