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

No user data is stored and the Signbank data is publicly available. Because of this security is not a big concern for this application.
Data integrity just use Django.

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
| P-1  | Adaptability   ||
    The system should be designed with modular architecture, to support the addition, modification, and removal of components and features.

    The system should be scalable, to support the growth of usage and the addition of new features and functionality.

    The system should be configurable, to allow users and administrators to change settings and options to meet their needs.

    The system should support the integration with other systems and services, to support interoperability and collaboration.

    The system should have a well-documented and clear development process, to support the rapid implementation of new features and changes.

| P-2a | Installability | The system should be packaged in a way that supports easy and efficient installation and deployment |
| P-2b | Installability | The system should have clear and well-documented installation instructions, to support users and administrators in the installation process |
| P-3  | Replaceability | The system should be designed with modular architecture, to allow for the easy replacement of individual components and features |

<!-- For some reason github wiki does not support footnotes so we fake it -->
<b id="f1">1:</b> Load times assumes the user has a 3G or better internet connection. [↩](#a1)

<b id="f2">2:</b> Numbers are based on [Google's](https://www.thinkwithgoogle.com/intl/en-154/marketing-strategies/app-and-mobile/how-stack-up-new-industry-benchmarks-for-mobile-page-speed/) best practices. [↩](#a2)[↩](#a3)

[Previous page](Introduction)
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Back to home](Home) 
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Next page](Use_cases)
