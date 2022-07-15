
**Issue:** 

There was a problem connecting to XNAT when trying to build an image: **XNAT ResponseError: Invalid status for response from XNAT Session for url ...**

**Reason:** 

It happens sometimes when there are other running containers on the background.

**Solution:** 

The problem got resolved by stopping the docker containers on the background.
To stop all Docker containers, simply run the following command in your terminal:

1. docker kill $(docker ps -q)
2. docker rm $(docker ps -a -q)
3. docker rmi $(docker images -q)