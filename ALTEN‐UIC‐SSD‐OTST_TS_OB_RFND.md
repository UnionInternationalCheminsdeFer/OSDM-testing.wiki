# OTST_TS_OB_RFND_1
## 1.1 Description
Scenario with an offer request based on a trip specification, booking request based on the response of the offer response. The booking 
will be fulfilled.
After fulfilling the booking request a refund, retrieve it, patch it with status confirmed. Retrieve the booking to test the refund was 
processed correctly.
Please note the GET refund offer service could not be implemented and can result in a HTTP 501 ( not implemented ) response. The 
scenario should be able to handle this. Also note that in this scenario there are two possible outcomes. In the OSDM technical meeting 
it was decided that refundOffers do not need to be persisted. Therefore, after patching the refund offer you have two possibilities:
- Refunded BookedOfferParts without a refundOffer
- Refunded BookedOfferParts with a confirmed refundOffer
The trip is based on a single outbound leg.
## 1.2 Sequence diagram
TODO : Add sequence diagram
## 1.3 Steps
1. Generate and send a post offer request with a trip specification
2. Generate and send a post booking request
3. Generate and send a post fulfillment request
4. Generate and send a get booking request
5. Generate and send a post refund offer request
6. Generate and send a get refund offer request
7. Generate and send a get booking request
8. Generate and send a patch refund offer request
9. Generate and send a get booking request
### 1.3.1 Generate and send a post offer request with a trip specification / get offer
Endpoint : POST /offers
Existing validation : 
 Status code 200
 validateOfferConformsToOfferSearchCriteria
 validateOfferResponse
### 1.3.2 Generate and send a post booking request
Endpoint : POST /bookings
Existing validation : 
 Status code 200
 validateBookingResponse
### 1.3.3 Generate and send a post fulfillment request
Endpoint : POST /bookings/{{booking_id}}/fulfillments
Existing validation : 
 Status code 200
### 1.3.4 Generate and send a and send a get booking request
Endpoint : GET /bookings/{{booking_id}}
Existing validation : 
 Status code 200
 checkFulFilledBooking
### 1.3.5 Generate and send a post refund offer request
Endpoint : POST /booking/{bookingId}/refund-offers
Existing validation : 
 Status code 200
 refundOffers element is present : pm.expect(pm.response.json().refundOffers).to.not.be.empty;
Response and new validation : 
````json
"refundOffers": [
{
"id": "string",
"summary": "Refund Offer for Paris-Barcelona Andre Dupont 2022-07-23",
"createdOn": "2024-07-04T16:01:02.115Z",
"validFrom": "2024-07-04T16:01:02.115Z",
"validUntil": "2024-07-04T16:01:02.115Z", #1 validUntil > now() + 10 min??
"confirmedOn": "2024-07-04T16:01:02.115Z",
"status": "PROPOSED", #2 <- check status = PROPOSED
"reimbursementStatus": "IMMEDIATE",
"reimbursementDateTime": "2024-07-04T16:01:02.115Z",
"appliedOverruleCode": "string", #3 <- check is omitted
"fulfillments": [
{
"id": "string", #4 <- returned and check equals the fulfillmentId from step 4
"status": "AVAILABLE",
"bookingRef": "string",
"summary": "string",
"createdOn": "2024-07-04T16:01:02.115Z",
"controlNumber": "string",
"bookingParts": […],
"availableUsage": {…},
"issuer": "string",
"fulfillmentDocuments": […],
"fulfillmentParts": […],
"securityFeatureLinks": […],
"_links": […]
}
],
"issuedFulfillments": […],
"issuedVouchers": […],
"refundFee": {
"currency": "CHF",
"amount": 0, #5 <- should be populated
"scale": 2,
"vats": […]
},
"refundableAmount": {
"currency": "CHF",
"amount": 25, #6 <- should be populated and equal the confirmedPrice from step 4
"scale": 2,
"vats": […]
},
"refundOfferBreakdown": {…},
"refundableAmount": {
"currency": "CHF",
"amount": 0,
"scale": 2,
"vats": […]
},
"bookingParts": […]
},
"reimbursementMethod": {
"paymentMethod": "string"
},
"_links": […],
"_links": […]
}
```