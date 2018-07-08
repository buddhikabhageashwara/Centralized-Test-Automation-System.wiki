# Centralized Test Automation System  

<a title="By Buddhikabhageashwara [CC BY-SA 4.0 
 (https://creativecommons.org/licenses/by-sa/4.0
)], from Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:CTAS_Logo.png"><img width="100" alt="CTAS Logo" src="https://upload.wikimedia.org/wikipedia/commons/a/a8/CTAS_Logo.png"></a>  

### 1.1 Introduction

Web applications are leading application category in many domains such as
ecommerce, medicine, finance, people management and education. There are many free
and commercial testing tools available in the market for automating testing of web
applications. One of the major drawback of available tools is free tools are not provided
features to work as a team. Main reason for this limitation is that all the tester’s tools
are placed in theirs computers locally and there is no interconnection among tools. In
some cases, the test report is created using Microsoft Excel. In addition to above
analysing past test case results become cumbersome with traditional local testing
system lack of centralized test and test result management system open an opportunity
to testers to cheat on test case execution and result reporting. Although the tester may
state that the test case was executed, it might not be executed against the new release
of the software. Another emerging aspect in the web application quality assurance is
test automation. When automating web application testing, testers have to go through
coding activities. They have to know a programing language like java, ruby, PHP, Perl
or python. These automation data is also saved in tester’s local computer most of the
times. When the local machine hard disk stops performing due to defect or damage,
then the tester’s whole data will lost.

As mentioned in above paragraphs, lot of problems are occurring because testing tool
is located in the tester’s machine. This project aims to introduce a centralized web
application testing and test automation system to overcome above mentioned problems.
In a centralized system, managers and supervisors don’t need to wait until email or the
excel sheet comes to them. They can check it through the system. Testers can’t cheat
on testing and reporting. Testers are not needed to do code because the proposed tool
will provide a GUI for the tester to automate the test. In any defect or failures at the
local machine, no data will be lost since data is stored and backed up in the centralized
server.

**1.2 Background & Motivation**

When the automating the web application testing is not centralized or doesn’t have a
GUI [5], testers will be faced to few problems. Even though test cases are executed
analyse test results are not an easy task for users. Complication of the report analyse
procedure (checking all emails and excel sheets), managers and supervisors who in
charge, may miss important details and it can be misleading when taking decisions.
Most of the time manual calculations are needed to be carried out by counting passed
and failed test cases of test runs. Generally reporting part is done by excel sheets and
share using emails. However tester are good at testing, testers may do mistakes or
testers may cheat on test case execution. One of significant problem in test automating
is testers have to familiar with a programing language. It will be a nightmare to the
testers. Testers have to use loops, if conditions, check errors etc. And also testers will
be made mistakes when create scripts for automate web application testing. In a case of
a failure in a local machine, tester’s data will be lost or can’t continue the process until
machine is fixed.

In Sri Lankan IT companies are not used centralized test automation systems due to few
reasons. First reason is there is no proper free tools for test automations. Whatever there
are exist free tools that tools are restricted mostly requires functionalities from user.
That features are come with the commercial version of that tools or just only for a
limited time period.

### 1.3 Other 

### TC Creation and Nature of the Users in the System

![](https://upload.wikimedia.org/wikipedia/commons/9/93/CTAS_TC_creation_flow.png)

Following procedure have to follow by the user to act on the system. should have an account for the user to pass the authentication process. After user is authorized to login to the system, user can create Test Cases within a Test Plan and also have to create Test Case Steps within a Test Case. After completing the Test Case creation, user can execute that created Test Cases. Test Case execute results can be viewed from reporting module according to user access levels. 

### Permission Matrix

![](https://upload.wikimedia.org/wikipedia/commons/c/c1/Permission_Matrix_CTAS.png)


   1. Level 1 user (Admin)

    Functionalities and Responsibilities: 

    * Create products
    * Created users are allocated to test plans according to managers, supervisors requests with proper access levels for create, delete, update test plans, test case and test case steps.
    * Create test plans
    * Create products

    Access levels:

    * Unlimited within the system


   2. Level 2 user (Manager,Supervisor)

    Functionalities and Responsibilities: 

    * Analyse test case execution results.
    * Order to allocate users for test plans.
    * Track the test case execution process of authorized test plans 

    Access levels:

    * If a level 1 user give access, can create test cases and test case steps. Can delete,update, execute too. But only within the authorized test plans.
    * Can view test plan execution results and logs and also allocated users for the test plan. But only within the authorized test plans.
    * Can’t create test plans and products.
 

   3. Level 3 user (tester)

    Functionalities and Responsibilities: 

    * Execute test cases.
    * Create test cases and test steps  

    Access levels:

    * If a level 1 user is given, access, should be able to create test cases and test case steps. Should be able to delete, update, execute too. But only within the authorized test plans.
    * Should be able to view test plan execution results for the test plan. But only within the authorized test plans.
    * Should not be able to create test plans and products. 

### Installation guide 

download the provided ctas.war and deploy it in apache tomcat as follow

<a title="By Buddhikabhageashwara [CC BY-SA 4.0 
 (https://youtu.be/3gNuTECQV5Y
)], from Wikimedia Commons and you tube" href="https://youtu.be/3gNuTECQV5Y"><img width="500" alt="CTAS Logo" src="https://upload.wikimedia.org/wikipedia/commons/d/d1/Deploy_CTAS_war_in_apache_tomcat.png"></a>  

set up centralized database connection settings and login

<a title="By Buddhikabhageashwara [CC BY-SA 4.0 
 (https://youtu.be/q1ofFHciWjA
)], from Wikimedia Commons and you tube" href="https://youtu.be/q1ofFHciWjA"><img width="500" alt="CTAS Logo" src="https://upload.wikimedia.org/wikipedia/commons/4/4d/Setup_centralized_database_connection_settings_and_login.png"></a> 

