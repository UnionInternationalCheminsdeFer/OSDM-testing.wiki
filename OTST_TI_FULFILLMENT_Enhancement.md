# Description
The scenario presumes that the following API calls have already been invoked:

* **POST /offers** (in order to collect the available offers, related to search criteria used)
* **POST /bookings** (in order to obtain a bookingid related to the booking of the selected offer - the offer concerns a seat accomodation for one passenger on one leg

The scenario includes

* **POST /bookings/{bookingId}/fulfillments** call using the bookingId returned in the POST /bookings invocation 
* optionally (in case of Code=200 in response to the previous API call) **GET /bookings/{bookingId}** call using the bookingId returned in the POST /bookings invocation


Scenario notes:

* The scenario is based on a one leg, one passenger booking.
* The booking is therefore related to only one of the offers (offer[i]) proposed in the response to the POST /offers invocation. 
* The offer[i].admissionOfferParts[0].availableFulfillmentOptions related to this offerId contains

 `"type": "ETICKET",`\
 `"media": "PDF_A4"`




## Fulfillment report display

![Fulfillment fields](https://github.com/UnionInternationalCheminsdeFer/OSDM-testing/blob/master/images/logo/Fulfillement%20required%20data.png)

The Fulfillment can be retrieved directly in the response of the POST /bookings/{bookingId}/fulfillments invocation in case of synchronous production and delivery of the fulfillmentDocument. 

It is possible also to deliver the fulfillmentDocument asynchronously. In this case the POST /bookings/{bookingId}/fulfillments can return a Code = 202 and a response containing optionally only a **warnings** section.
The fullfillment can be retrieved with a GET /bookings/{bookingId} API call.

In any case

the fulfillemt minimum elements to be displayed are

* id: unique id of the fulfillmet
* status: the status of fulfillment
* bookingRef: the id of the booking the fulfillment is part of
* createdOn: the creation timestamp of the fulfillment
* controlNumber: Ticket Control Number
* fulfillmentDocuments containing
> > 1. medium: media type of the fulfillemt (e.g. PDF_A4)
> > 2. type: type of the fulfillemt (e.g. ticket)
> > 3. content: base64 encoded binary of the actual fulfillment document
> > 4. format: physical format of the document provided in the content field in Mime-Type format, e.g. application/pdf

# Suggested Validations
POST /bookings/{bookingId}/fulfillments (or the GET /bookings/{bookingId}) response should respect the following relations
* fulfillments[0].bookingRef is equal to the bookingid in POST /bookings/{bookingId}/fulfillments request (equal also to the booking.id field in the POST /bookings response)
* createdOn should be the timestamp of the POST /bookings/{bookingId}/fulfillments execution
* status = FULFILLED
* fulfillments[0].fulfillmentDocuments should contain

`  "fulfillmentDocuments": [   {`\
      `"medium": "PDF_A4",`\
      `"type": "TICKET",`\
      `"content": "<the content>",`\
      `"format": "application/pdf"`\
   `}]`

## Verifications inside the pdf document
TBD

* passenger data contained in the document should match the fulfillment document provider supported data subset of the last version of the passenger received by the provider via the POST /bookings or the PATCH /bookings/{bookingId}/passengers/{passengerId} API call. In this scenario (no patch) the data should match the data contained in POST /bookings request e.g.

  `"passengerSpecifications": [` \
    `{` \
      `"externalRef": "111111",` \
      `"dateOfBirth": "2000-02-02",` \
      `"detail": {` \
        `"firstName": "PassName1",` \
        `"lastName": "PassSurname1",` \
        `"email": "test1@test.it",` \
        `"phoneNumber": "1111111"` \
      `},` \
      `"type": "PERSON",` \
      `"gender": "MALE"` \
    `}` \
  `]` \

* purchaser data contained in the document should match the fulfillment document provider supported data subset of the last version of the purchaser received by the provider via the POST /bookings or the PATCH /bookings/{bookingId}/purchaser API call. In this scenario (no patch) the data should match the data contained in POST /bookings request e.g.

`  "purchaser": {` \
    `"detail": {` \
      `"firstName": "purchaserName",` \
      `"lastName": "purchaserSurname",` \
      `"email": "test@test.it",` \
      `"phoneNumber": "10101010"` \
    `}` \
  `}` \

* offer data cross verifications
* price data cross verifications
* accomodation cross verifications

