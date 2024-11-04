The goal of the scenario is to test the capability to update the PAX info in 2 stages:

Stage 1: update all possible pax info 1 after the other and check the response
IF code 200 (update succesful), send a get booking to check the PAX info was really updated
If error code, check the error info sent and log a warning to advice this parameter is not supported
If no response log a warning in the report (we can assume the system does not support this update requested and thus do not reply.

Stage 2: Select one parameter supported and one not supported, and send one update request with both together...
Check the reply (we should have a wrning advising that one element was not updated as not supported)
Send a get booking to check the supported element was updated

