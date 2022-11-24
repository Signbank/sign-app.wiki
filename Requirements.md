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
| PE-1 | Time behaviour       | The application should load content in less then 3 seconds and should target under 1.3 seconds. [^1][^2] |
| PE-2 | Resource utilization | Network request size should be less then 500KB [^2] |
| PE-3 | Capacity             | Persistent storage and cache size? |

[^1]: Load times assumes the user has a 3G or better internet connection.
[^2]: Numbers are based on [Google's](https://www.thinkwithgoogle.com/intl/en-154/marketing-strategies/app-and-mobile/how-stack-up-new-industry-benchmarks-for-mobile-page-speed/) best practices.

#### Compatibility (Necessary?)

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| C-1  | Co-existance         | Does the application share resources? [IBM definition](https://www.ibm.com/docs/en/zos/2.1.0?topic=fallback-understanding-coexistence) |
| C-2  | Interoperability     | Communication between the application and Signbank is done through API calls that use JSON format to send and receive data? |

#### Usability

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| U-0  | Appropriateness recognizability  | Not applicable |
| U-1  | Learnability              | The application should be easy to use and require minimal explanation to operate |
| U-2  | Operability               | |
| U-3  | User error protection     ||
| U-4  | User interface aesthetics ||
| U-5  | Accessibility             ||

#### Reliability (Is this a priority?)

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| R-1  | Maturity        ||
| R-2  | Availability    ||
| R-3  | Fault tolerance ||
| R-4  | Recoverability  ||

#### Security

What data is stored? Because if no data is stored of the user and all the sign are publicly available then security becomes less of a concern.

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| S-1  | Confidentiality ||
| S-2  | Integrity       ||
| S-3  | Non-repudiation ||
| S-4  | Accountability  ||
| S-5  | Authenticity    ||


#### Maintainability

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| M-1  | Modularity    | The application should be able to easily switch components like the database or front end |
| M-2  | Reusability   | Not a concern? |
| M-3  | Analysability | ? |
| M-4  | Modifiability ||
| M-5  | Testability   | The application should be easy to test on different levels. From specific components to the entire application |

#### Portability

| Code |         Type         | Description |
|:----:| -------------------- | ----------- |
| P-1  | Adaptability   ||
| P-2  | Installability ||
| P-3  | Replaceability ||

[Previous page](https://github.com/Signbank/sign-app/wiki/Introduction)
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Back to home](https://github.com/Signbank/sign-app/wiki/Home) 
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Next page](https://github.com/Signbank/sign-app/wiki/Use_cases)
