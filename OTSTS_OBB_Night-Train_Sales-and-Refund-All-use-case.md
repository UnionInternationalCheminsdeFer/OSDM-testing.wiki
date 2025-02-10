Description
xxxxxxxxxxx

Scenario
xxxxxxxx
Example data
xxxxxxx
Suggested Validations per step
Verifications:

1-4 xxx
5 xxxxx

# Description
The scenario will request offers for Night trains based on the parameters set in the Trip file (Date hour of departure, O&D, Passenger type, etc..;) Not knowing the type of offer sent back, the scenario will analyze the response to provide information on the number of offers provided in the "OfferCollectionResponse".


Two types of night train offers will be checked.
* Bed in compartment
* Private compartment

## Assertions(POST /offers response) :
* Standard check of an offer response 

### In addition for Night train offers. 
Locate `BERTH` or `COUCHETTE` offers in response
*  `reservationOfferParts.availablePlaces.accommodationType` is `BERTH `or `COUCHETTE` and `accommodationSubType` != `COMPARTMENT` **This is a bed in compartment offer**
*  `reservationOfferParts.availablePlaces.accommodationType` is `BERTH `or `COUCHETTE` and `accommodationSubType` is `COMPARTMENT` **This is a private compartment offer** 

**Checks for _Private_ Compartment offer**
* admissionOfferParts.minGroupItemsToBeBooked = 1 and admissionOfferParts.maxGroupItemsToBeBooked = 1. reservationGroup.reservationRefs.id points out a 
* reservationOfferPart with accommodationType `BERTH `or `COUCHETTE`and accommodationSubType = 'COMPARTMENT'

* reservationOfferParts.numberOfPrivateCompartments > 0

* reservationOfferParts.offerMode = `COLLECTIVE`

* All passengers referenced in reservationOfferPart.passengerRefs
* All passengers referenced in admissionOfferParts.passengerRefs
* offerSummary.overallAccommodationType = `BERTH` or `COUCHETTE`

**Checks for _bed in_ compartment offer**
* admissionOfferParts.minGroupItemsToBeBooked = 1 and admissionOfferParts.maxGroupItemsToBeBooked = 1. 
* reservationGroup.reservationRefs.id points out a reservationOfferPart with accommodationType `BERTH `or `COUCHETTE`and accommodationSubType != COMPARTMENT

* reservationOfferParts.numberOfPrivateCompartments = 0

* reservationOfferParts.offerMode = `INDIVIDUAL`
* reservationOfferParts.availablePlaces.

* One admissionOfferParts and reservationOfferParts for each passenger
* Only one passenger referenced in reservationOfferPart.passengerRefs
* At least one of `MALE`, `FEMAIL`, `X` in  admissionOfferParts.passengerRefs.placeProperties 
* offerSummary.overallAccommodationType = `BERTH` or `COUCHETTE`

## Assertions(POST /bookings ) :
**Bed in compartment request**
```json
{
    "offers": [
        {
            "offerId": "54d0d9b0-fb44-45fd-aea9-8127a74fe399",
            "placeSelections": [
                {
                    "reservationId": "b9ffc761-f20b-4237-a421-d5b4b2e6fada",
                    "accommodations": [
                        {
                            "passengerRefs": [
                                "1efe5534-c925-6740-8a3d-7c581ff02d9f"
                            ],
                            "accommodationType": "BERTH",
                            "accommodationSubType": "ANY_SEAT",
                            "placeProperties": [
                                "MALE"
                            ]
                        }
                    ],
                    "tripLegCoverage": {
                        "tripId": "c650fb8f-3f92-4f15-9dd1-ef0492260e9e",
                        "legId": "5f6dd0a8-7c3b-4430-a788-f8cbee9078dc"
                    }
                }
            ],
            "passengerRefs": [
                "1efe5534-c925-6740-8a3d-7c581ff02d9f"
            ]
        }
    ],
    "passengerSpecifications": [
        {
            "externalRef": "1efe5534-c925-6740-8a3d-7c581ff02d9f",
            "type": "PERSON"
        }
    ],
    "externalRef": "578fa100-0bb7-4767-a8a9-e185722e98a5"
}
```
**Response assertions.**
* Standard check of a booking response 

Additional assertions for _Private_ compartment:
* bookedOffers.admissions.offerMode = `COLLECTIVE`
* bookedOffers.reservations.offerMode = `COLLECTIVE`
* accommodationType = `BERTH` or `COUCHETTE`\
* accommodationSubType = `COMPARTMENT`\
* placeNumbers more than one number e.g 16-18

```json
"reservations": [
	{
		"placeAllocation": {
			"accommodationType": "BERTH",
			"accommodationSubType": "COMPARTMENT",
			"reservedPlaces": [
				{
					"id": "22CD78",
					"passengerIds": [
 					      "00c243c4-0e2d-42c3-af02-b28000c56f12"
					],
					"vehicleNumber": "23",
					"coachNumber": "23",
					"placeDescription": "16-18",
					"placeNumbers": [
						"16-18"
					],
					"placeProperties": []
				}
			],
```
Additional assertions for _Bed in_ compartment:
* bookedOffers.admissions.offerMode = `INDIVIDUAL`
* bookedOffers.reservations.offerMode = `INDIVIDUAL`
* accommodationType = `BERTH` or `COUCHETTE`\
* accommodationSubType != `COMPARTMENT`\
* One placeNumber
```json

	"reservations": [
		{
			"placeAllocation": {
				"accommodationType": "BERTH",
				"accommodationSubType": "ANY_SEAT",
				"reservedPlaces": [
					{
						"id": "22CD7A",
						"passengerIds": [
							"1122efe6-0d41-458b-9b7c-b28000d689d4"
						],
						"vehicleNumber": "23",
						"coachNumber": "23",
						"placeDescription": "16-18",
						"placeNumbers": [
							"17"
						],
						"placeProperties": [
							"MEN",
							"MIDDLE_BED"
						]
					}
				],
```