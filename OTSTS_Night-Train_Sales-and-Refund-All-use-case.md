
# Description
The scenario will request offers for Night trains based on the parameters set in the Trip file (Date hour of departure, O&D, Passenger type, etc..;) Not knowing the type of offer sent back, the scenario will analyze the response to provide information on the number of offers provided in the "OfferCollectionResponse" and locate typical Night train offers.

## Senarios
Two types of night train offers will be checked. Probably divided in two separate scenarios.
* Bed/Couchette in compartment
* Private compartment for seats, couchettes and birth

Same steps shall be passed through, as for the normal day train scenario.
* Search offers
* Book offers
* Add purchaser and traveler details
* Fulfill
* Refund
The offer scenarios check the TLT ticket model with reservations connected by reference to an admission.

## Assertions(POST /offers response) :
* Start to do the day train assertions on the offer response 

### In addition for Night train offers. 
Locate `BERTH` or `COUCHETTE` offers in response
*  `reservationOfferParts.availablePlaces.accommodationType` is `BERTH `or `COUCHETTE` 

**Checks for _Private_ Compartment offer**
* `admissionOfferParts.minGroupItemsToBeBooked` = 1 and `admissionOfferParts.maxGroupItemsToBeBooked` = 1. 
* `reservationGroup.reservationRefs.id` points out a reservationOfferPart with accommodationType `BERTH `or `COUCHETTE`
* reservationOfferParts.numberOfPrivateCompartments > 0
* reservationOfferParts.offerMode = `COLLECTIVE`

* All passengers referenced in reservationOfferPart.passengerRefs
* All passengers referenced in admissionOfferParts.passengerRefs
* `offerSummary.overallAccommodationType` = `BERTH` or `COUCHETTE`

**Checks for _BERTH_ compartment offer**
* `admissionOfferParts.minGroupItemsToBeBooked` = 1 and `admissionOfferParts.maxGroupItemsToBeBooked` = 1. 
* `reservationGroup.reservationRefs.id` points out a reservationOfferPart with accommodationType `BERTH`
* `reservationOfferParts.numberOfPrivateCompartments` = 0 or null
* At least one of `MEN`, `LADIES`, `MIXED` in  `reservationOfferParts.availablePlaces.placeProperties`
* `offerSummary.overallAccommodationType` = `BERTH`

**Checks for _COUCHETTE_ compartment offer**
* `admissionOfferParts.minGroupItemsToBeBooked` = 1 and `admissionOfferParts.maxGroupItemsToBeBooked` = 1. 
* `reservationGroup.reservationRefs.id` points out a reservationOfferPart with accommodationType `COUCHETTE`
* `reservationOfferParts.numberOfPrivateCompartments` = 0 or null
* At least one of `MEN`, `LADIES`, `MIXED` in  `reservationOfferParts.availablePlaces.placeProperties`
* `offerSummary.overallAccommodationType` = `COUCHETTE`


## Assertions(POST /bookings ) :
### Bed in compartment
**Request**

```json
{
    "offers": [
        {
            "offerId": "{{offerId}}",
            "placeSelections": [
                {
                    "reservationId": "{{reservationId}}",
                    "accommodations": [
                        {
                            "passengerRefs": [
                                "P1"
                            ],
                            "accommodationType": "BERTH",             <== From offer response
                            "accommodationSubType": "ANY_SEAT",       <== From offer response
                            "placeProperties": [                      
                                "MIXED",                              <== One of gender placeProperties in offer response "MEN", "LADIES" or "MIXED"
                                "UPPER"                               <== If wanted not needed
                            ]
                        }
                    ],
                    "tripLegCoverage": {
                        "tripId": "{{tripId}}",
                        "legId": "{{legId}}"
                    }
                }
            ],
            "passengerRefs": [
                "P1"
            ]
        }
    ],
    "passengerSpecifications": [
        {
            "externalRef": "P1",
            "type": "PERSON"
        }
    ],
    "externalRef": "578fa100-0bb7-4767-a8a9-e185722e98a5"
}
```
**Response assertions.**
* Start to do the day train assertions on the booking response 

Additional assertions for _Bed in_ compartment:
* `bookedOffers.admissions.offerMode` = `INDIVIDUAL`
* `bookedOffers.reservations.offerMode` = `INDIVIDUAL`
* `accommodationType`= `BERTH` or `COUCHETTE`
* reservationOfferParts.numberOfPrivateCompartments = 0
* One placeNumber given
* verify that the selected gender placeProperties from the request is equal to one actually booked present in the response


### Private compartment 

**Request**

```json
{
    "offers":[
        {
            "offerId": "a04b1d16-3fd9-4ef4-acdf-eb16304833b8",
            "placeSelections": [
                {
                    "reservationId": "72f94146-7b6d-4fc0-ac29-f497d894359d",
                    "accommodations": [
                        {
                            "passengerRef": "{{passengerId}}",
                            "accommodationType": "BERTH",
                            "accomodationSubType": "COMPARTMENT"
                        }
                    ],
                    "tripLegCoverage": {
                        "tripId": "14a3b5a6-816f-4b7d-b106-2c67ba1ae395",
                        "legId": "88e88eef-8af9-4164-90a2-9251ccdc8e01"
                    }                    
                }
            ],
            "passengerRefs": ["{{passengerId}}"],
            "throughTicketTags": []
        }

    ],
    "passengerSpecifications": [
        {
            "externalRef": "{{passengerId}}",
            "type": "PERSON"
        }
    ],
    "promotionCodes": [],
    "externalRef": "EXTREF1"

}
```
**Response assertions.**
* Start to do the day train assertions on the booking response 

Additional assertions for _Private_ compartment:
* `bookedOffers.admissions.offerMode`= `COLLECTIVE`
* `bookedOffers.reservations.offerMode` = `COLLECTIVE`
* `accommodationType` = `BERTH` or `COUCHETTE`
* reservationOfferParts.numberOfPrivateCompartments > 0
* amount of placeNumbers = amount of passengerRefs

## Post booking assertions
To validate all next steps we can run same assertions as for day trains