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
        - **Trip tripIndex Summary:**
        - Number of trip legs: trip.legs.length
        - Start Time: trip.startTime
        - End Time: trip.endTime
        - Leg legIndex Details:
            - Start Stop Place Name: leg.timedLeg.start.stopPlaceName
            - End Stop Place Name: leg.timedLeg.end.stopPlaceName
            - Vehicle Numbers: leg.timedLeg.service.vehicleNumbers
            - Line Numbers: leg.timedLeg.service.lineNumbers
### 1.3.2 Get Place Maps for Reservation of Offer (Bileto env)
Endpoint : GET /availabilities/place-map
Existing validation : 
- Status code 200
### 1.3.3 Generate and send a post booking request
Endpoint : POST /bookings
Existing validation : 
- Status code 200
- validateBookingResponse

New validation :
- Booking ID: response.booking.id
- Booking Code: response.booking.bookingCode
- External Reference: response.booking.externalRef
- Created On: response.booking.createdOn
- Provisional Price: response.booking.provisionalPrice.amount response.booking.provisionalPrice.currency
- Number of Passengers: response.booking.passengers.length
- **Passenger passengerIndex Details:**
  - Passenger ID: passenger.id
  - Type: passenger.type
  - Date of Birth: passenger.dateOfBirth
  - Cards: passenger.cards
- **Trip tripIndex Summary: trip.summary**
  - Trip ID: trip.id
  - Direction: trip.direction
  - Start Time: trip.startTime
  - End Time: trip.endTime
  - Duration: trip.duration
  - Distance: trip.distance meters`);
  - **Leg legIndex Details:**
	  - Leg ID: leg.id
	  - Start Stop Place Name: leg.timedLeg.start.stopPlaceName
	  - End Stop Place Name: leg.timedLeg.end.stopPlaceName
	  - Start Time: leg.timedLeg.start.serviceDeparture.timetabledTime
	  - End Time: leg.timedLeg.end.serviceArrival.timetabledTime
	  - Vehicle Numbers: leg.timedLeg.service.vehicleNumbers
	  - Line Numbers: leg.timedLeg.service.lineNumbers
### 1.3.4 Generate and send a post fulfillment request
Endpoint : POST /bookings/{{booking_id}}/fulfillments
Existing validation : 
- Status code 200
### 1.3.5 Generate and send a and send a get booking request
Endpoint : GET /bookings/{{booking_id}}
Existing validation : 
- Status code 200
- checkFulFilledBooking

New validation :
- Booking ID: response.booking.id
- Booking Code: response.booking.bookingCode
- External Reference: response.booking.externalRef
- Created On: response.booking.createdOn
- Provisional Price: response.booking.provisionalPrice.amount response.booking.provisionalPrice.currency
- ConfirmedPrice: response.booking.confirmedPrice.amount response.booking.confirmedPrice.currency
- Number of Passengers: response.booking.passengers.length
- **Passenger passengerIndex Details:**
  - Passenger ID: passenger.id
  - Type: passenger.type
  - Date of Birth: passenger.dateOfBirth
  - Cards: passenger.cards
- **Trip tripIndex Summary: trip.summary**
  - Trip ID: trip.id
  - Direction: trip.direction
  - Start Time: trip.startTime
  - End Time: trip.endTime
  - Duration: trip.duration
  - Distance: trip.distance meters`);
  - **Leg legIndex Details:**
	  - Leg ID: leg.id
	  - Start Stop Place Name: leg.timedLeg.start.stopPlaceName
	  - End Stop Place Name: leg.timedLeg.end.stopPlaceName
	  - Start Time: leg.timedLeg.start.serviceDeparture.timetabledTime
	  - End Time: leg.timedLeg.end.serviceArrival.timetabledTime
	  - Vehicle Numbers: leg.timedLeg.service.vehicleNumbers
	  - Line Numbers: leg.timedLeg.service.lineNumbers

## 1.4 Variables
### 1.4.1 New variables
- admissionPart.price.amount
- admissionPart.price.currency
- admissionPart.summary
- leg.id
- leg.timedLeg.end.serviceArrival.timetabledTime
- leg.timedLeg.end.stopPlaceName
- leg.timedLeg.service.lineNumbers
- leg.timedLeg.service.vehicleNumbers
- leg.timedLeg.start.serviceDeparture.timetabledTime
- leg.timedLeg.start.stopPlaceName
- offer.offerSummary.minimalPrice.amount
- offer.offerSummary.overallAccommodationSubType
- offer.offerSummary.overallAccommodationType
- offer.offerSummary.overallFlexibility
- offer.offerSummary.overallServiceClass.name
- offer.offerSummary.overallTravelClass
- passenger.cards
- passenger.dateOfBirth
- passenger.id
- passenger.type
- product.isTrainBound
- product.summary
- product.type
- reservation.createdOn
- reservation.id
- reservation.price.amount
- reservation.price.currency
- reservation.summary
- reservation.validFrom
- reservation.validUntil
- response.anonymousPassengerSpecifications.length
- response.anonymousPassengerSpecifications.map
- response.booking.bookingCode
- response.booking.confirmedPrice.amount
- response.booking.confirmedPrice.currency
- response.booking.createdOn
- response.booking.externalRef
- response.booking.id
- response.booking.passengers.length
- response.booking.provisionalPrice.amount
- response.booking.provisionalPrice.currency
- trip.direction
- trip.distance
- trip.duration
- trip.endTime
- trip.id
- trip.legs.length
- trip.startTime
- trip.summary

## 1.5 Library update (function.js implementation)
Existing methods has been analysed to keep the format for new method 
Below is the list of the new methods to implement with parameters
- displayOfferResponse
- displayBookingResponse
- displayFulFilledBookig