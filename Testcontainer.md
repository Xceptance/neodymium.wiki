## Testcontainer

[Testcontainer](https://testcontainers.com/) is an open source framework providing throwaway containers for testing using [Docker](https://www.docker.com/). This enables us provide a controlled enviroment for testing, if you want to mock third party services or communication.

#### Configuring Testcontainer usage

To use testcontainers we simply enable it for a specific browser configuration in the `browser.properties` file. For this use the `.testcontainer` property. Following is an example how to do this.

```
browserprofile.Chrome_1200x768.testcontainer = true
```

#### Configuring timeouts

Sometimes the startup of a Docker container takes a bit longer depeding on your enviroment. For this you can define a timeout, after which the operation is aborted. Note that as a default testcontainer will retry creating the container a total of 3 times. The timeout counts for each of those retrys. A custom timeout is set as follows.

```
browserprofile.Chrome_1200x768.testcontainerTimeout = 30
```
If you do not provide a timeout the default is set to 60 s.