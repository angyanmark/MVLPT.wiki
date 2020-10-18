With a general approach we will use feature branches in github and protect the development branch with “minimum reviewer” and “successful build pipeline” policy. The pipeline will check every component of our program that they can be built so with that approach the development branch will be always compilable.

We will also test our components with the following tools:

Parser:
* **AFL:** american fuzzy lop is a free software fuzzer that employs genetic algorithms in order to efficiently increase code coverage of the test cases
* **Valgrind:** programming tool for memory debugging, memory leak detection, and profiling

Frontend:
The frontend will be implemented in Angular 2+, a TypeScript-based open-source web application framework.
* **ESLint:** static code analysis tool for identifying problematic patterns found in JavaScript 
(also TypeScript) code
* **Protractor:** end-to-end test framework for Angular and AngularJS applications

Backend:
The backend will be implemented in the ASP.NET Core framework with a REST API approach.
* **Roslynator:** collection of 500+ analyzers, refactorings and fixes for C#
* **Postman:** API testing tool
* **OWASP Cheatsheat:** .NET security tips for developers
