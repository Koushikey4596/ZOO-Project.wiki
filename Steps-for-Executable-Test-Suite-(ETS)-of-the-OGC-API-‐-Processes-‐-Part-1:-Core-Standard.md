# For executing the test on the team engine for OGC API - Processes - Part 1: Core Standard, the following steps can be considered:

## Setup ZOO-Project on the local machine 
## Setup the OGC Cite test server on a local machine using the documentation included within the Dockerfile [1]
## Run the tests for OGC API - Processes - Part 1: Core from local machine, cite test instance using local ZOO-Project instance as Instance Under Test (IUT in the JAVA code associated with the CITE team code available from here [2]
## We had some errors While building docker and setting up and running the team engine on a local server. To debug the error, we did the following steps:

### Modify etc/apt/sources.list to get an apt-get update.
### Build team engine with latest team engine GitHub repository 
### Modify the source code [3] by adding debugging information
### Using Dockerfile [4] to build the teamengine and the ETS locally 
### We can see the request body content and the URL to which it is sent using docker logs.
### Then, the part where the issue is can be identified, and the error can be debugged.

[1] [https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/Dockerfile](https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/Dockerfile)

[2] [https://github.com/opengeospatial/ets-ogcapi-processes10](https://github.com/opengeospatial/ets-ogcapi-processes10)

[3] [https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/src/main/java/org/opengis/cite/ogcapiprocesses10/jobs/Jobs.java](https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/src/main/java/org/opengis/cite/ogcapiprocesses10/jobs/Jobs.java)

[4] [https://github.com/ZOO-Project/ZOO-Project/blob/main/docker/ets-ogcapi-processes/Dockerfile](https://github.com/ZOO-Project/ZOO-Project/blob/main/docker/ets-ogcapi-processes/Dockerfile)



	
