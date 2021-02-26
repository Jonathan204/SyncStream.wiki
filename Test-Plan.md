# Test Plan for SyncStream
## ChangeLog
|    Version    | Change Date  |    By  | Description |
|:-------------:|:------------:| :-----:|:-----------:|
|     1.0       | 02/24/2021   | Editor | Description |
|               |              |        |             |
|               |              |        |             |

- [Introduction](#introduction)
  * [Scope](#scope)
      + [In-Scope](#inscope)
      + [Out-of-Scope](#outscope)
  * [Quality Objective](#quality)
  * [Roles and Responsibilities](#roles)
- [Test Methodology](#methodology)
  * [Overview](#testoverview)
  * [Test Levels](#levels)
  * [Test Completeness](#completeness)
- [Test Deliverables](#deliverables)
- [Resource & Environment Needs](#resources)
  * [Testing Tools](#tools)
  * [Test Environment](#environments)
- [Terms/Acronyms](#terms)

## Introduction <a name="introduction"></a>
Brief introduction of the test strategies, process, workflow and methodologies used for the project

### Scope <a name="scope"></a>
#### In-Scope <a name="inscope"></a>
Scope defines the features, functional or non-functional requirements of the software that will be tested 
#### Out-of-Scope <a name="outscope"></a>
Out-Of-Scope defines the features, functional or non-functional requirements of the software that will NOT be tested

### Quality Objective <a name="quality"></a>
Here make a mention of the overall objective that you plan to achieve without your testing.

Some objectives of your testing project could be

* Ensure the Application Under Test conforms to functional and nonfunctional requirements
* Ensure the AUT meets the quality specifications defined by the client
* Bugs/issues are identified and fixed before go live

### Roles and Responsibilities <a name="roles"></a>

|        Name        |  Net ID | GitHub username |    Role     |
|:------------------:|:-------:|:---------------:|:-----------:|
| Michael Bathie     | 7835010 | mjbathtub       |  Developer  |
| Jonathan Kuz       | 7809395 | Jonathan204     |  Developer  |
| Christian Melendez | 7815755 | chris-mega      |  Developer  |
| Cole Voelpel       | 7820372 | ColeVoelpel     |  Developer  |

## Test Methodology <a name="methodology"></a>
### Overview <a name="testoverview"></a>
Our project will implement unit tests, integration tests, and system tests. This will give us the ability to deeply analyze all part of the system, assuring its completeness 

### Test Levels <a name="levels"></a>
Unit tests will be our main primary way of testing the individual components of our system. We can then use integration tests as a way to ensure these components are interacting with each other in the way we expect. Finally, we will introduce system or acceptance tests as a final check to guarantee the system is functioning properly at the user level. .  

### Test Completeness <a name="completeness"></a>
A few criteria to check Test Completeness would be
* 100% unit test coverage on all components
* Integration test coverage across application seams
* All unit and integration tests are run automatically with github action CI
* All open bugs are fixed or will be fixed in next release
* All files have a consistent appearance with prettier

## Test Deliverables <a name="deliverables"></a>
* Test Plan
* Test Cases 
* Requirement Traceability Matrix
* Bug Reports

## Resource & Environment Needs <a name="resources"></a>
### Testing Tools <a name="tools"></a>
List of tools required to test the project:
* Testing library: Jest
* Automation Tools: Github Workflow-NodeCI
 
### Test Environment <a name="environments"></a>
It mentions the minimum hardware requirements that will be used to test the Application.  
Following software’s are required in addition to client-specific software. 
* Windows 10
* Github Workflow - NodeCI

## Terms/Acronyms <a name="terms"></a>
Make a mention of any terms or acronyms used in the project

|  TERM/ACRONYM |           DEFINITION          |
|:-------------:|:-----------------------------:|
|       API     | Application Program Interface |
|       AUT     | Application Under Test        |
|       CI      | Continuous Integration        |