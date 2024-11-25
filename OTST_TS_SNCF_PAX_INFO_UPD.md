The goal of the scenario is to test the capability to update the PAX info in 2 stages:

Stage 1: update all possible pax info 1 after the other and check the response
IF code 200 (update succesful), send a get booking to check the PAX info was really updated
If error code, check the error info sent and log a warning to advice this parameter is not supported
If no response log a warning in the report (we can assume the system does not support this update requested and thus do not reply.

Stage 2: Select one parameter supported and one not supported, and send one update request with both together...
Check the reply (we should have a wrning advising that one element was not updated as not supported)
Send a get booking to check the supported element was updated

Stage 3: Some carrier allowed possibility ton update 1,2 or 3 character into the passenger name.
The goal is to try the update for 1, 2, 3 and 4 characters, and check if the passenger name was updated.




# Scenario

1.Generate and send a post offer request with a trip specification

2.Generate and send a post booking request

3.Generate and send a PATCH /bookings/passengers request

4.Generate and send a Get booking request 



# Suggested Validations per step

Step 1 to 2: same validation as made in the Offer/Book scenario

Stage 1 - Step 3/4:
For each pax info, update the field using the PATCH /bookings/passengers request
Check the response
IF the code 200 (update succesful) THEN send a GET booking request to control if the passenger info was really updated.
IF code erreur THEN controle the error message and log a warning to advice this parameter is not supported.
IF no response THEN log a warning in the report (we can assume the system does not support this update requested and thus do not reply).

Stage 2 - Step 3/4:

Select one parameter supported and one not supported, and send one update request with both together... Check the reply (we should have a warning advising that one element was not updated as not supported) 
Send a get booking to check the supported element was updated

Stage 3 - Step 3/4:

For the passenger name, update 1 character, check the response code and made a GET booking to verify the name
Made the same step for an update of 2, 3 and 4 characters.