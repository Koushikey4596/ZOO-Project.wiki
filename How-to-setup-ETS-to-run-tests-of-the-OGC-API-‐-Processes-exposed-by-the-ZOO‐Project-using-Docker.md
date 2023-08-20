# From a Web Browser

1. Setup ZOO-Project on the local machine
2. Setup the OGC Cite test server on a local machine using the documentation included within the Dockerfile [1]
3. Open localhost:8080/teamengine in your web browser and login to the OGC Validator portal [2]
4. Run the tests for OGC API - Processes - Part 1: Core from the local machine, cite test instance using local ZOO-Project instance as Instance Under Test (IUT in the JAVA code associated with the CITE team code available from here [3]
5. To debug the errors while building docker and setting up and running the team engine on a local server following steps can be followed:

- Modify the source code file [4] for that particular error and add debugging information
- Build the docker file and execute the test again.
- Get the request body content and the URL to which it is sent using docker logs.
- The part where the issue is can be identified and the error can be debugged.

[1] [https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/Dockerfile](https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/Dockerfile)

[2] [https://localhost:8080/teamengine](https://localhost:8080/teamengine)

[3][ https://github.com/opengeospatial/ets-ogcapi-processes10]( https://github.com/opengeospatial/ets-ogcapi-processes10)

[4] [https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/src/main/java/org/opengis/cite/ogcapiprocesses10/jobs/Jobs.java](https://github.com/opengeospatial/ets-ogcapi-processes10/blob/master/src/main/java/org/opengis/cite/ogcapiprocesses10/jobs/Jobs.java)


# From the Command Line Interface

1. Go to ZOO-Project main repository [1] and switch to the `Action` tab [2]
2. Select the Docker Image CI workflow to run the Docker image container [3]
3. Execute the test by running `build.sh` file [4]
4. The executed test results can be observed after executing step 14, i.e., `Run the ETS for OGC-API Processes section`. [5]


[1] [https://github.com/ZOO-Project/ZOO-Project](https://github.com/ZOO-Project/ZOO-Project)

[2] [https://github.com/ZOO-Project/ZOO-Project/actions](https://github.com/ZOO-Project/ZOO-Project/actions)

[3] [https://github.com/ZOO-Project/ZOO-Project/actions/workflows/docker-image.yml](https://github.com/ZOO-Project/ZOO-Project/actions/workflows/docker-image.yml)

[4] [https://github.com/ZOO-Project/ZOO-Project/actions/runs/5811142262/job/15753671952](https://github.com/ZOO-Project/ZOO-Project/actions/runs/5811142262/job/15753671952)

[5] [https://github.com/ZOO-Project/ZOO-Project/actions/runs/5811142262/job/15753671952#step:14:1](https://github.com/ZOO-Project/ZOO-Project/actions/runs/5811142262/job/15753671952#step:14:1)
