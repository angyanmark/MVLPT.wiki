# Requirements

## Target of evaluation
![pasted image 0](https://user-images.githubusercontent.com/43880678/96346425-1b116700-109c-11eb-9d10-42af54494d65.png)

## Security requirements and objectives
Aspect|Security requirements|Security objective
-|-|-
Confidentiality|Personal data must protected from external entities|Data encryption, access control
Integrity|Only administrators should modify existing data|Access control
Availability|Web store should support browser version >= x|Browser version detection
Authentication|Only registered users should view the images and comment on them|User authentication mechanism
Authorization|Users must login before accessing the site|Secure service
Auditing|Login attempts must be recorded|Logging facilities

## Threat assessment

### Use cases
![pasted image 0 (1)](https://user-images.githubusercontent.com/43880678/96346431-1e0c5780-109c-11eb-8133-c502734d5d28.png)
### Potential points of attack:
* To steal the uploaded images
* To steal user information (IP, username-password pairs etc)
### Possible attack interfaces
* Frontend: SQL injection, XSS attack
* WebAPI: sending malicious data
### Threat agents
* Script kiddies
* CrySyS Lab
* Cyber crime organization
* State sponsored attacker groups
### Abuse cases
* Users should not upload GBs of data in one request
* DDoS

## Risk assessment
Risk|Probability|Impact
-|-|-
Hackers stealing user data|High|Critical
Hackers stealing images|Low|High
DDoS attack|Medium|Medium
Users trying to upload too big files|High|Low
SQL Injection|High|Critical
XSS attack|High|Critical
Uploading malicious files|Medium|High

## Countermeasures
* Password based authentication
* Not storing user passwords in database as plain text
* Filter input on arrival
* Encode data on output
* Use appropriate response headers
* Content Security Policy
* Input normalization
* Limiting file size

# Design

## Component diagram for WebShop backend
![design](https://user-images.githubusercontent.com/24491701/96348198-5a918080-10a7-11eb-8304-1b73257fc21d.png)

# Test plan

With a general approach, we will use feature branches on GitHub and protect the development branch with "minimum reviewer" and "successful build pipeline" policy. The pipeline will check every component of our program that they can be built, so with that approach, the development branch will always be compilable.

We will also test our components with the following tools:

Parser:
* **AFL:** _american fuzzy lop_ is a free software fuzzer that employs genetic algorithms in order to efficiently increase code coverage of the test cases
* **Valgrind:** programming tool for memory debugging, memory leak detection and profiling

Frontend:
The frontend will be implemented in Angular 2+, a TypeScript-based open-source web application framework.
* **ESLint:** static code analysis tool for identifying problematic patterns found in JavaScript (also TypeScript) code
* **Protractor:** end-to-end test framework for Angular and AngularJS applications

Backend:
The backend will be implemented in the ASP.NET Core framework with a REST API approach.
* **Roslynator:** collection of 500+ analyzers, refactorings and fixes for C#
* **Postman:** API testing tool
* **OWASP Cheatsheat:** .NET security tips for developers
