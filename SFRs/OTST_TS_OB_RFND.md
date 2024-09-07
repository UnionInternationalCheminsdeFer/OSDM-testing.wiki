# OTST_TS_OB_RFND: Offer Booking Refund Scenario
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
`{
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
}`
## Suggested Validations per step
Verifications:
* 1-4 Validation by the Offer/Book/Ticket scenario
* 5 Check that refundOffer are returned with status 
    * PROPOSED
    * validUntil  now() + 10mm (value to be checked)
    *appliedOverruleCode is ommited for the happy flow
    *The posted fullfillmentId is returned
    *RefundFee and returnAmount are populated
* 6 If implemened, same validation than step 5
* 7 The refundOffer is part of a booking with the same validation as for step 5
*8 same verification as step 5, but status = CONFIRMED
*9 Check following elements
    *Fullfilments.dtatus = REFUNDED
    *BookedOffer.Admission.status = REFUNDED
    *BookedOffer.Admission.refundAmount has a value

# OTST_TS_OB_RFND_2: Offer Booking Refund with reason code "Payment Failure" Scenario
## Description
Scenario with an offer request based on a trip specification, booking request based on the
response of the offer response. The booking will be fulfilled.
After fulfilling the booking request a refund with a specific overrule code, retrieve it, patch it with
status confirmed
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
`{
"type": "OTST_TS_OB_RFND_2",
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
"operator_code": "urn:uic:rics:1",
“overruleCode”: “PAYMENT_FAILURE”
}`
## Suggested Validations per step
Verifications:
* 1-4 Validation by the Offer/Book/Ticket scenario
* 5 Check that refundOffer are returned with status 
    * PROPOSED
    * validUntil  now() + 10mm (value to be checked)
    *appliedOverruleCode = "PAYMENT_FAILURE"
    *The posted fullfillmentId is returned
    *RefundFee and returnAmount are populated
* 6 If implemened, same validation than step 5
* 7 The refundOffer is part of a booking with the same validation as for step 5
*8 same verification as step 5, but status = CONFIRMED
*9 Check following elements
    *Fullfilments.dtatus = REFUNDED
    *BookedOffer.Admission.status = REFUNDED
    *BookedOffer.Admission.refundAmount has a value

# OTST_TS_OB_RFND_3: Offer Booking Refund with reason code "CODE_DOES_NOT_EXIST" Scenario
## Description
Scenario with an offer request based on a trip specification, booking request based on the
response of the offer response. The booking will be fulfilled.
After fulfilling the booking request a refund with a specific overrule code, retrieve it, patch it with
status confirmed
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
`{
"type": "OTST_TS_OB_RFND_3",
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
"operator_code": "urn:uic:rics:1",
“overruleCode”: “CODE_DOES_NOT_EXIST”
}`
## Suggested Validations per step
Verifications:
* 1-4 Validation by the Offer/Book/Ticket scenario
* 5 HHTTP code 406 (not acceptable) 
    * PROPOSED
    * validUntil  now() + 10mm (value to be checked)
    *appliedOverruleCode = "PAYMENT_FAILURE"
    *The posted fullfillmentId is returned
    *RefundFee and returnAmount are populated
*6 Check following elements
    *Fullfilments.dtatus = FULLFILLED
    *BookedOffer.Admission.status = FULLFILLED
    *BookedOffer.Admission.refundAmount has no value

# OTST_TS_OB_OFFER : Offer content display and validation
