# Zoo-Project Proposal: Getting ready with ZOO-Project for the OGC Compliance Testing
## Brief description of the idea

The ZOO-Project is an SDI manager that allows users to build their own map and web applications using Map server as the Open Geospatial Consortium (OGC) services engine. The ZOO Project is an open-source implementation of the OGC's (Open Geospatial Consortium) Web Processing Service (WPS) standard. WPS Interface Standard provides rules for standardizing how inputs and outputs (requests and responses) for geospatial processing services (e.g., polygon overlay). WPS also standardizes how a client can request the execution of a process and how the output from the process is handled. The ZOO-Project consists of four components: 
* ZOO-Kernel: C implementation of a WPS-compliant server that allows management and chaining of individual WPS services.
* ZOO-Services: A collection of geospatial tools implemented according to the WPS standard. These tools include methods from open-source libraries such as from open-source libraries: GDAL, GRASS GIS, Orfeo Toolbox, CGAL, and SAGA GIS.
* ZOO-API: A server-side JavaScript API managing available WPS services
* ZOO-Client: A client-side JavaScript API for communicating with a WPS server.
During the GSoC main focus is on making the WPS 2.0.0 test suite work properly. The async tests are still wrong and should be fixed; this will be done during the GSoC. The next and final step will be to get the WPS 1.0.0 test suite working and comprehensive enough to fix the Test Suite or the ZOO-Project.

## The state of the software
The ZOO-Project provides ready-to-use services implemented in C and Python. These services are based on open-source libraries and are compliant with OGC standards, with minor modifications in their source code. Currently, the ZOO-Project does include some tests that are run automatically from the GitHub action. These tests are specifically designed for the project. This proposal aims to define the test based on OGC test suites (OGC Test Engine). So, after this project, these tests from test suites will be validated automatically on every single build from the GitHub action.

## Project Idea
The project's main idea is to run test suites so that Zoo-Project gets ready for successful OGC compliance certification. To achieve this, the following steps can be taken:

* To setup ZOO-Project on the host machine
* To setup the OGC Cite test server on the host machine using the documentation included within the Dockerfile ([https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/Dockerfile](https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/Dockerfile))
* To run the tests for OGC API - Processes - Part 1: Core from local cite test instance using local ZOO-Project instance as Instance Under Test (IUT in the JAVA code associated with the CITE team code available ([https://github.com/opengeospatial/ets-ogcapi-processes10](https://github.com/opengeospatial/ets-ogcapi-processes10))]

Moving from OGC API - Processes - Part 1: Core to WPS 2.0.0. can also be added as a second step for the project.
We can then focus on making the WPS 2.0.0 test suite work properly during the GSoC. The async tests are still wrong and should be fixed; this will be done during the GSoC. The next and final step will be to get the WPS 1.0.0 test suite working and comprehensive enough to fix the Test Suite or the ZOO-Project.

## Future developments
After GSoc is completed, the ZOO-Project is expected to be ready for successful OGC compliance certification.

## Timeline
I am considering spending 40 hours a week on this project so that in 3 months, I can develop a fully functional and tested code. The breakdown of time duration in which I am planning to do this is as follows:
### 5th April – 15th April:
I will go through every constraint required in the project. This includes understanding the working and code of the Zoo Project completely. I will also completely understand the previous year's work done by the contributors. I will also get familiar with the WPS server, which can handle services implemented in various programming languages during this period. The existing ZOO-Kernel supports C, C++, and JS implementations, so I am planning to polish my programming skills in the above-mentioned programming libraries. 

### 15th April – 3rd May:
I will try to spend 20 hours a week during this tenure because of the tentative schedule of my End-semester exams at my institute. I plan to improve the skills required for making documentation during this tenure.

### 4th May – 28th May: Community Bonding period 

My institute exams will be over by now. I will continue to understand the above-mentioned software and libraries. The Community Bonding Period will also help me know the community's code of conduct, processes, and work culture and the mentors.

### 29th May to 20th August
I plan to code most of the project in this tenure.

### Official Coding Period Phase 1
* Week 1 to Week 4 (29th May – 9th July 2023)
I plan on making the WPS 2.0.0 test suite work properly. During the 4th week, I plan to start working on my Phase 2 Coding Period synopsis and do the partial testing of the Phase 1 code.

### Official Coding Period Phase 2 
* 10th July- 14th July
* First Evaluation period- Mentors will evaluate me for my phase 1 Coding period.
* Week 5 to Week 8 (14th July – 28th August 2023)
I plan to implement the main project idea in this period. Until now, the async tests are still wrong and should be fixed. Building on the Coding Period Phase 1 output, I plan to move to the second step, which should be moving from OGC API - Processes - Part 1: Core to WPS 2.0.0. In the initial period, I would have to get familiar with the WPS server, which can handle services implemented in various programming languages used in the project. In this period also, I will do partial testing of the code. Since this implementation will be significant for the completion of the project, it may get extended to the Coding period Phase 3 too. 

### Official Coding Period Phase 3
* 28th August – 4th September
* Second Evaluation period- Mentors will evaluate me for my phase 2 coding period.
* Week 9 to Week 12 (4th September- 6th November)
Final complete testing and documentation. If I cannot finish the Test Suite or the ZOO-Project fixed in Phase 2, I will complete it first. After that, I plan to test the whole code in this period. I will also start working on the documentation.
