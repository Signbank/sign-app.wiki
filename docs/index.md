#  Documentation

Here you will find the documentation for the Sign app. In this documentation the purpose and the functionality of the app is described.
It will also show the deployment of the app and give an installation guide for people that want to contribute in developing the app.

## Introduction

The sign app is meant for people that want to learn a sign language. With the app the user can learn signs by watching a video of the sign.
This app is meant as a publicly available interface for the [Signbank](https://signbank.cls.ru.nl/) video's with the addition to of lists of words that the user can learn and take a test to see if they have learnt all the different signs.

The backend uses Django 4.1 with python 3.10 and the app is developed with Flutter and is targets Android and IOS phones.
The signs are taken from the Signbank which is connects with the app through a restful API.

This document focuses on the design of the Sign app to give a better understanding of how all the different components work and how the communicate with each other.
It should also give some insight into the functionality of the application and its constraints. Which in turn should highlight some of the made decisions based on these attributes.

This document makes use of the [C4 models](https://c4model.com/) and other diagrams to show the full scope of the application.

## Requirements

In this section the functional requirements will be shown in a high-level use-case diagram. 
After that the non functional requirements are described.
These non functional requirements are based on the [ISO/IEC 25010](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010) standard.
Only the most relevant non functional requirements for this application are discussed in this document.

The high-level use-cases will be described in more detail in the next section.

Stakeholders for this project are the developers at [Humanities lab](https://www.ru.nl/facultyofarts/research/humanities-lab/) and [Onno Crasborn](https://github.com/ocrasborn).
The main and (at the moment) only relevant actor for the functional requirements is the user.

### High-level Use Cases 

In the diagram below show the main functional components of the application. 

![Use case diagram](./Media/Use_case_diagram.png)

### Non functional requirements

#### Performance efficiency

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| PE-1 | Time behaviour       | The system should load content in less than 3 seconds and should target under 1.3 seconds <sup id="a1">[1](#f1)</sup><sup id="a2">[2](#f2)</sup> |
| PE-2 | Resource utilization | Network request should be less than 500 KB in size <sup id="a3">[2](#f2)</sup> |
| PE-3 | Capacity             | The system should be designed with scalability in mind, allowing it to handle increases in capacity requirements, such as storage and network data, as needed |


#### Compatibility 

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| C-1a | Co-existence         | The system should be compatible with other systems and technologies in the shared environment |
| C-1b | Co-existence         | The system should follow established standards and protocols for communication and data exchange with other systems |
| C-2  | Interoperability     | The system should provide mechanisms for exchanging data, such as APIs, to allow other systems to access and use its data |

#### Usability

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| U-1a | Learnability              | The system should have a low learning curve, allowing users to quickly become proficient with its use |
| U-1b | Learnability              | The system should allow users to discover features and functions through intuitive navigation and exploration |
| U-2  | Operability               | The system should have a clear and straightforward user interface that is easy to understand and use |
| U-3a | User error protection     | The system should validate user inputs to ensure they are in the correct format and within the specified range |
| U-3b | User error protection     | The system should provide clear and concise error messages that explain why an error has occurred and how to correct it |
| U-4a | User interface aesthetics | The system should have a visually appealing design, using colors, typography, and imagery that are consistent with the brand and appealing to users |
| U-4b | User interface aesthetics | The system should have a clean and uncluttered user interface that is easy to navigate and understand |

#### Reliability 
The reliability of the system is not a priority.
The reason for this is that Signbank does not prioritize reliability and may experience downtime, which may result in the system being unable to access information from Signbank.
The ability to perform the intended use cases is sufficient, and any errors or system downtime would not have a significant impact.
Therefore, it is accepted that the system has low availability and low fault tolerance.

#### Security

All the data used by Signbank is publicly available and the aim is to minimize the storage of user data.
To create a personal list, the user must identify themselves, making this sensitive information that must be kept secure.
Although security is a concern for all data, it is especially critical for sensitive information.
To ensure the security of the server against attacks, best practices from Django will be followed.

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| S-1a | Confidentiality | The system should use strong encryption for sensitive data transmission and storage |
| S-1b | Confidentiality | The system should implement access controls to restrict access to sensitive information based on roles and permissions |
<!-- | S-3  | Non-repudiation | The system should use digital signatures and secure authentication mechanisms to ensure the identity of parties involved in transactions | -->
<!-- | S-4  | Accountability  | The system should have a clear and well-documented process for logging and auditing actions, to support evidence of participation | -->
<!-- | S-5  | Authenticity    || -->

#### Maintainability

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| M-1  | Modularity    | Components should be interchangeable, allowing different components to be substituted for each other, if needed |
| M-2  | Reusability   | The system should be designed to be easily reusable, with clear interfaces and well-defined functionality |
| M-3a | Analysability | The system should have clear and well-documented architecture, with a clear understanding of the relationships between components |
| M-3b | Analysability | The system should have clear and well-documented testing and quality assurance processes, to support analysis of system performance and reliability |
| M-4a | Modifiability | The system should be modular, with components that can be easily added, removed, or modified |
| M-4b | Modifiability | The system should have clear and well-documented interfaces, to support integration and extension |
| M-5a | Testability   | The system should be designed with testability in mind, with clear separation between components and well-defined functionality |
| M-5b | Testability   | The system should have clear and well-documented testing processes and tools, to support efficient and effective testing |

#### Portability

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| P-1a | Installability | The system should be packaged in a way that supports easy and efficient installation and deployment |
| P-1b | Installability | The system should have clear and well-documented installation instructions, to support users and administrators in the installation process |
| P-2  | Replaceability | The system should be designed with modular architecture, to allow for the easy replacement of individual components and features |
<!-- | P-1  | Adaptability   | The system should be designed with modular architecture, to support the addition, modification, and removal of components and features | -->

<!-- For some reason github wiki does not support footnotes so we fake it -->
<b id="f1">1:</b> Load times assumes the user has a 3G or better internet connection. [↩](#a1)

<b id="f2">2:</b> Numbers are based on [Google's](https://www.thinkwithgoogle.com/intl/en-154/marketing-strategies/app-and-mobile/how-stack-up-new-industry-benchmarks-for-mobile-page-speed/) best practices. [↩](#a2)[↩](#a3)

## Use-case Description

In this part of the documentation the high-level use-cases from chapter [High-level use-cases](#high-level-use-cases) are described in a fully dressed use-case form. This is done to get a better understanding of the functional requirements of the application.

### Search for a sign

Here the use-case *"Search for a sign"* is described. This use-case consist of two parts. Searching for a sign with a word and searching for a sign trough the use of hand shapes and location of the hands.

#### Search for a sign with a word

The user wants to translate a word from their language into their chosen sign language.

<table>
<tbody>
  <tr>
    <td><b>Primary actor</b></td>
    <td colspan="2">User</td>
  </tr>
  <tr>
    <td><b>Brief Description</b></td>
    <td colspan="2">The user wants to know how to do a specific word in a sign language. So the user searches for that word and get a list of video's back depicting how to to perform that sign.</td>
  </tr>
  <tr>
    <td><b>Main Succes Scenario</b></td>
    <td><b>Actor Action</b></td>
    <td><b>System Responsibility</b></td>
  </tr>
  <tr>
    <td></td>
    <td>1. The user searches for a sign by typing in a word </td>
    <td>2. The system shows a list with all the signs that match the search query </td>
  </tr>
  <tr>
    <td></td>
    <td>3. The user selects one of the signs from the list</td>
    <td>4. The system shows the video of the selected sign</td>
  </tr>
  <tr>
    <td><b>Alternative Scenario</b></td>
    <td></td>
    <td>2a. The system can't find any signs matching the search query</td>
  </tr>
  <tr>
    <td></td>
    <td>2b. The user stops searching or tries again and then the use case continues at step 1</td>
    <td></td>
  </tr>
</tbody>
</table>

#### Search for a sign with hand shape

The user wants to know the meaning of a sign.

<table>
<tbody>
  <tr>
    <td><b>Primary actor</b></td>
    <td colspan="2">User</td>
  </tr>
  <tr>
    <td><b>Brief Description</b></td>
    <td colspan="2">The user wants to know the meaning of a sign in their language. The user can search for the sign by giving information of the sign like the location, number of hands, movement direction and hand shape. If all these criteria match a specific sign the user will be redirected to a video page of the selected sign.</td>
  </tr>
  <tr>
    <td><b>Main Succes Scenario</b></td>
    <td><b>Actor Action</b></td>
    <td><b>System Responsibility</b></td>
  </tr>
  <tr>
    <td></td>
    <td>1. The user navigates to the correct page</td>
    <td>2. The system shows multiple options for the location where the sign could take place, like the head or the stomach</td>
  </tr>
  <tr>
    <td></td>
    <td>3. The user selects a location</td>
    <td>4. The system asks how many hands where used for the sign</td>
  </tr>
  <tr>
    <td></td>
    <td>5. The user gives the amount of hands used</td>
    <td>6. The system shows different movement directions for the sign</td>
  </tr>
  <tr>
    <td></td>
    <td>7. The user selects a movement direction that corresponds to the sign</td>
    <td>8. The system shows multiple hand shapes that could be used in the sign</td>
  </tr>
  <tr>
    <td></td>
    <td>9. The user selects a hand shape</td>
    <td>10. The system shows information of the sign that matches the given input</td>
  </tr>
  <tr>
    <td><b>Alternative Scenario</b></td>
    <td></td>
    <td>4a/6a/8a The system has found a limited size of signs matching the given input and shows a list of these signs instead of asking for more options </td>
  </tr>
  <tr>
    <td></td>
    <td>4b/6b/8b The user selects a sign from the list</td>
    <td>4c/6c/8c The system shows information of that sign</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>10a. The can't find any signs matching the given input</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>10b. The system discards the last given input and shows all the now matching signs. If there are no matching sign the system repeats this step</td>
  </tr>
  <tr>
    <td></td>
    <td>10c. The user selects a sign from the given list. If no signs match the users intent than the user can stop searching or tries again and the use case starts at step 1</td>
    <td></td>
  </tr>
</tbody>
</table>

<!-- <table> -->
<!-- <tbody> -->
<!--   <tr> -->
<!--     <td><b>Primary actor</b></td> -->
<!--     <td colspan="2">User</td> -->
<!--   </tr> -->
<!--   <tr> -->
<!--     <td><b>Brief Description</b></td> -->
<!--     <td colspan="2"></td> -->
<!--   </tr> -->
<!--   <tr> -->
<!--     <td><b>Preconditions</b></td> -->
<!--     <td colspan="2"></td> -->
<!--   </tr> -->
<!--   <tr> -->
<!--     <td><b>Postconditions</b></td> -->
<!--     <td colspan="2"></td> -->
<!--   </tr> -->
<!--   <tr> -->
<!--     <td><b>Main Succes Scenario</b></td> -->
<!--     <td><b>Actor Action</b></td> -->
<!--     <td><b>System Responsibility</b></td> -->
<!--   </tr> -->
<!-- </tbody> -->
<!-- </table> -->

## System context

This page shows the most zoomed out view of the system. It shows an overview of the different systems that are in use.
The Sign app makes use of the Signbank to get the sign language data.
This data is then displayed to the user and the user only interacts with the Sign app.

In the [containers](Containers) page the Sign app system will be discussed in more detail.


### System context diagram
![System context diagram](./Media/System_Context_Diagram.drawio.png)

## System containers

As can be seen in the diagram below the Sign app system consists of three containers. 
A mobile front end that gets data from the Signbank and a back end that provides data for the front end.
The last container is an SQLite database where user data is stored.

### System container diagram
![System container diagram](./Media/Container_diagram.png)

## API requests

### Signbank

This request is used to get all the signs from the Signbank which the user has searched for. It Looks for which translation in the given dataset starts with the search term that the user has specified. This endpoint returns the name of the signs that match the search options and also returns a thumbnail and video URL.

Request type: **GET**

| Arguments    | Required | Type | Description       |
| ------------ |:--------:|:----:| ----------------- |
| Search  | :white_check_mark: | String  | The search term that will be used to filter all the signs in the Signbank. It will search for all the translations of a sign that start with the search term. For example if you search for *"a"* it will return all the signs where a translation starts with *"a"* like *"accept"*.|
| Dataset | :white_check_mark: | Integer | The dataset that the users would like to use, like NGT or ASL. The dataset is represented as its ID in the Signbank database. So NGT becomes *"5"* when handeling this request.|
| Results | :white_check_mark: | Integer | The results limits the amount of signs that are returned to the given value.|

#### Request example

```
$ curl {base_url}/dictionary/gloss/api/?search=ac&dataset=5&results=2
```

#### Response example

```
[
  {
    "sign_name": "ACCEPTEREN-A",
    "video_url": "glossvideo/NGT/AC/ACCEPTEREN-A-51.mp4",
    "image_url": "glossimage/NGT/AC/ACCEPTEREN-A-51.png"
  },
  {
    "sign_name": "ACCEPTEREN-B",
    "video_url": "glossvideo/NGT/AC/ACCEPTEREN-B-3277.mp4",
    "image_url": "glossimage/NGT/AC/ACCEPTEREN-B-3277.png"
  }
]
```

This is the same endpoint as the one above but with a post a list of sign id's can be given to retrieve the same information of a whole set.

Request type: **POST**

| Arguments    | Required | Type | Description       |
| ------------ |:--------:|:----:| ----------------- |
| Post body  | :white_check_mark: | List of integers  | Json list of integers that contains all the id's of the signs that you want the name and media info from | 

#### Request example

```
$ curl {base_url}/dictionary/gloss/api/
```

#### Response example

```
[
  {
    "sign_name": "ACCEPTEREN-A",
    "video_url": "glossvideo/NGT/AC/ACCEPTEREN-A-51.mp4",
    "image_url": "glossimage/NGT/AC/ACCEPTEREN-A-51.png"
  },
  {
    "sign_name": "ACCEPTEREN-B",
    "video_url": "glossvideo/NGT/AC/ACCEPTEREN-B-3277.mp4",
    "image_url": "glossimage/NGT/AC/ACCEPTEREN-B-3277.png"
  }
]
```
