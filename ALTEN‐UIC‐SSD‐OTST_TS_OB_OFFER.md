# OTST_TS_OB_OFFER
## 1.1 Description
Scenario with an offer request based on a trip specification, booking request based on the response of the offer response. The booking 
will be fulfilled.
After fulfilling the booking request a refund, retrieve it, patch it with status confirmed. Retrieve the booking to test the refund was 
processed correctly.
The trip is based on a single outbound leg.
## 1.2 Sequence diagram
![OTST_TS_OB_RFND Sequence diagram](https://github.com/UnionInternationalCheminsdeFer/OSDM-testing/blob/3_refund_scenario_implementation/images/SSD/diagram_sequence_offer.png)
## 1.3 Steps
1. Generate and send a post offer request with a trip specification
2. Generate and send a post booking request
3. Generate and send a post fulfillment request
4. Generate and send a get booking request
### 1.3.1 Generate and send a post offer request with a trip specification / get offer
Endpoint : POST /offers
Existing validation : 
- Status code 200
- validateOfferConformsToOfferSearchCriteria
- validateOfferResponse
### 1.3.2 Get Place Maps for Reservation of Offer (Bileto env)
Endpoint : GET /availabilities/place-map
Existing validation : 
- Status code 200

New validation :
- **Offer index Details:**
    - Minimal Price amount: offer.offerSummary.minimalPrice.amount
    - Overall Flexibility: offer.offerSummary.overallFlexibility
    - Overall ServiceClass: offer.offerSummary.overallServiceClass.name
    - Overall TravelClass: offer.offerSummary.overallTravelClass
    - Overall AccommodationType: offer.offerSummary.overallAccommodationType
    - Overall AccommodationSubType: offer.offerSummary.overallAccommodationSubType
    - **Admission Offer Part partIndex:**
        - Summary: admissionPart.summary
        - Price: admissionPart.price.amount admissionPart.price.currency
        - **Included Reservation reservationIndex:**
            - ID: reservation.id
            - Summary: reservation.summary
            - Created On: reservation.createdOn
            - Valid From: reservation.validFrom
            - Valid Until: reservation.validUntil
            - Price: reservation.price.amount reservation.price.currency
        - **Product productIndex:**
            - Product Summary: product.summary
            - Product Type: product.type
            - Train is bound: product.isTrainBound
        - **Business type:**
            - NRT: Train is not bound, and no included reservations (isTrainBound & includedReservations values)
            - TLT: Train is bound, but no included reservations (isTrainBound & includedReservations values)
            - IRT: Train is bound, and included reservations present (isTrainBound & includedReservations values)
    - **Number of passengers: response.anonymousPassengerSpecifications.length**
        - Type: response.anonymousPassengerSpecifications.map
        - Cards: response.anonymousPassengerSpecifications.map
        - Trip tripIndex Summary: trip.summary
        - Number of trip legs: trip.legs.length
        - Start Time: trip.startTime
        - End Time: trip.endTime
            - Leg legIndex Details:
                - Start Stop Place Name: leg.timedLeg.start.stopPlaceName
                - End Stop Place Name: leg.timedLeg.end.stopPlaceName
                - Vehicle Numbers: leg.timedLeg.service.vehicleNumbers
                - Line Numbers: leg.timedLeg.service.lineNumbers
### 1.3.3 Generate and send a post booking request
Endpoint : POST /bookings
Existing validation : 
- Status code 200
- validateBookingResponse
### 1.3.4 Generate and send a post fulfillment request
Endpoint : POST /bookings/{{booking_id}}/fulfillments
Existing validation : 
- Status code 200
### 1.3.5 Generate and send a and send a get booking request
Endpoint : GET /bookings/{{booking_id}}
Existing validation : 
- Status code 200
- checkFulFilledBooking


## 1.4 Variables
### 1.4.1 Reused variables
- leg_1_start_stop_place_ref
- leg_1_start_datetime
- leg_1_end_stop_place_ref
- leg_1_end_datetime
- leg_1_product_category_ref
- leg_1_product_category_name
- leg_1_product_category_short_name
- leg_1_vehicle_number
- leg_1_operator_code
- OFFER. SEARCH_CRITERIA_CURRENCY
- OfferPartType.RESERVATION
- ServiceClassType.STANDARD
- TravelClass.SECOND
- FulfillmentOptionType.ETICKET
- FulfillmentMediaType.PDF_A4
- OFFER.PASSENGER_SPECIFICATIONS
- OFFER.SEARCH_CRITERIA
- OFFER.FULFILLMENT_OPTIONS
- SCENARIO_TYPE
- offer_id
- offer
- offers
- booking_external_ref
- booking_id
- passenger_id
- PREBOOKED
- FULFILLED
- refund_id
### 1.4.2 New variables
- status
- bookingConfirmedPrice
- refunFee
- refundFeeAmount
- refundableAmount
- refundAmount
- fulfillments
- fulfillmentsId
- validUntil
- validUntilBookedOffers
- admissionsStatus
- appliedOverruleCode
- expectedOverruleCode
- refundOffer

## 1.5 Library update (function.js implementation)
Existing methods has been analysed to keep the format for new method 
Below is the list of the new methods to implement with parameters
- osdmRefundSearchCriteria(legDefinitions, overruleCode) ==> Matching happy and non-happy flow with mandatory parameter
- osdmRefundSpecification(legDefinitions, overruleCode) ==> Do we need separate method for Refund specifications ?
- displayOfferResponse
- displayBookingResponse
- displayFulFilledBookig
- checkFulfilledRefund
    - validationLogger
    - Correct price is used on refund, compared to offer
    - passenger element is present and returned
- validateRefundResponse(OFFER.PASSENGER_SPECIFICATIONS, OFFER.OVERRULECODE_OPTIONS, refundId, 
SCENARIO_TYPE)
    - validationLogger
    - refundOffers element is present (Correct refund offer is returned)
    - passenger element is present and returned
    - refundOffer.validUntil ==> Used to check: 1; 7; 13; 19
    - refundOffer.status ==> Used to check: 2; 8; 14; 20
    - appliedOverruleCode ==> Used to check: 3; 9; 15; 21
    - refundOffer.fulfillmentId ==> Used to check: 4;10; 16; 22
    - refundFee ==> Used to check: 5; 11; 17; 23
    - refundableAmount ==> Used to check: 6;12; 18; 24
    - bookedOffer.admissions.refundAmount ==> Used to check: 25
    - bookedOffer.admissions.status ==> Used to check: 26
    - fulfillments.status ==> Used to check: 27
- validateGetBookingResponseBeforeRefund
- validatePatchRefundResponse(PATCH ? Using same checks as validateRefundResponse)
- validateOfferConformsToOfferSearchCriteria(offer)
    - Refund is available
    - Refund with OverruleCode is available
- validateGetOfferResponseAfterRefund
    - validationLogger
    - Refund offers are returned
 - Correct Refund with overruleCode are returned