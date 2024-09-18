## Description
Scenario with an offer request based on a trip specification, booking request based on the
response of the offer response. The booking will be fulfilled.
After fulfilling the booking request a refund, retrieve it, patch it with status confirmed.
Retrieve the booking to test the refund was processed correctly.
The trip is based on a single outbound leg
## Scenario
1. Generate and send a post offer request with a trip specification
2. Generate and send a post booking request
3. Generate and send a post fulfillment request
4. Generate and send a get booking request
5. Generate and send a post refund offer request
6. Generate and send a get refund offer request
7. Generate and send a get booking request
8. Generate and send a patch refund offer request
9. Generate and send a get booking request
## Example data
```
{
"type": "OTST_TS_OB_RFND_1",
"currency": "EUR",
"service_class": "STANDARD",
"travel_class": "SECOND",
"origin": "urn:uic:stn:8400058",
"destination": "urn:uic:stn:8727100",
"start_datetime": "%TRIP_DATE%T07:00:00+02:00",
"end_datetime": "%TRIP_DATE%T10:20:00+02:00",
"product_category_ref": "",
"product_category_name": "",
"product_category_short_name": "",
"vehicle_number": "OSDM_101",
"operator_code": "urn:uic:rics:1"
}
```
## Suggested Validations per step
Verifications:
* 1-4 Validation by the Offer/Book/Ticket scenario
* 5 Check that refundOffer are returned with status 
    * PROPOSED
    * validUntil  now() + 10mm (value to be checked):
    * appliedOverruleCode is ommited for the happy flow
    * The posted fullfillmentId is returned
    *RefundFee and returnAmount are populated
* 6 If implemened, same validation than step 5
* 7 The refundOffer is part of a booking with the same validation as for step 5
* 8 same verification as step 5, but status = CONFIRMED
* 9 Check following elements
    * Fullfilments.status = REFUNDED
    * BookedOffer.Admission.status = REFUNDED
    * BookedOffer.Admission.refundAmount has a value
* 9 Validate the price comparing the refundableAmount (the refund amount calaculated based on the refund condition for this booking minus the refund fees) 
![OSDM RefundableAmount description](https://github.com/UnionInternationalCheminsdeFer/OSDM-testing/blob/master/images/logo/Refund_RefundableAmount%20checks.png)
with the sum of the refundableamount of the of the refundOfferBreakDownItems. 
![OSDM RefundOfferBreakdownitem description](https://github.com/UnionInternationalCheminsdeFer/OSDM-testing/blob/master/images/logo/Refund_refundOfferBreakDownItems%20checks.png)

The refundable amount should be equal to the "refund amount found in "refundamount" in the referenced offerpart (admission, reservation, ancillaries) provided with a get booking after refund minus the refundFee of the RefundOfferBreakdownitem provided as a post refund request.