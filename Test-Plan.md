# Test Plan for SyncStream
## ChangeLog
|    Version    | Change Date  |    By  | Description |
|:-------------:|:------------:| :-----:|:-----------:|
|     1.0       | 02/25/2021   | Michael | Created Initial Plan|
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
Because of our agile development process, we're taking on an incremental testing strategy. In this project we'll be  
implementing unit tests, integration tests, and system tests.

### Scope <a name="scope"></a>
#### In-Scope <a name="inscope"></a>
We'll be testing the frontend components, backend calls, the seams between the architecture layers and API calls.
#### Out-of-Scope <a name="outscope"></a>  
We'll not be directly testing 3rd party API's like Google Maps and Spotify's API.
### Quality Objective <a name="quality"></a>
* Bugs/issues are identified and fixed before they are introduced into the main branch.
* Ensure application can successfully handle errors.  
* We hope to achieve exceptional working software quality.  

### Roles and Responsibilities <a name="roles"></a>

|        Name        |  Net ID | GitHub username |    Role     |
|:------------------:|:-------:|:---------------:|:-----------:|
| Michael Bathie     | 7835010 | mjbathtub       |  Developer  |
| Jonathan Kuz       | 7809395 | Jonathan204     |  Developer  |
| Christian Melendez | 7815755 | chris-mega      |  Developer  |
| Cole Voelpel       | 7820372 | ColeVoelpel     |  Developer  |

## Test Methodology <a name="methodology"></a>
### Overview <a name="testoverview"></a>
Our project will implement unit tests, integration tests, and system tests. This will give us the ability to deeply analyze all part of the system,  assuring its completeness  

### Test Levels <a name="levels"></a>
Unit tests will be our main primary way of testing the individual components of our system. We can then use integration tests as a way to ensure these   components are interacting with each other in the way we expect. Finally, we will introduce system or acceptance tests as a final check to guarantee the   system is functioning properly at the user level.  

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
* Bug Reports  

## Resource & Environment Needs <a name="resources"></a>
### Testing Tools <a name="tools"></a>
List of tools required to test the project:
* Testing library: Jest
* Automation Tools: Github Workflow-NodeCI
* Acceptance Test tool: Cypress
* Code Cleanliness: Prettier 
 
### Test Environment <a name="environments"></a>  
Following software’s are required in addition to client-specific software.   
* Windows 10
* Github Workflow - NodeCI

## Terms/Acronyms <a name="terms"></a>

|  TERM/ACRONYM |           DEFINITION          |
|:-------------:|:-----------------------------:|
|       API     | Application Program Interface |
|       AUT     | Application Under Test        |
|       CI      | Continuous Integration        |