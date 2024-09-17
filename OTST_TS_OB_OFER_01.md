`Work In Progress`
# Description
The scenario will request offers based on the parameters set in the Trip file (Date hour of departure, O&D, Passenger type, etc..;)
Not knowing the type of offer sent back, the scenario will analyse the response to provide information on the number of offers provided in the "OfferCollectionResponse"
And for the offer that will be selected for the next step of the scenario, display in the report information about the offer for the tester to know what he validated using those Trip parameters.
### Offer report display
Based on the following data struture diagramm 
![OSDM data structure diagramm](https://github.com/UnionInternationalCheminsdeFer/OSDM-testing/blob/master/images/logo/Offer%20display%20and%20validation%20SFR%20data%20structure.png)
The Offer minimum elements to be displayed are 
1. The Offer summary information 
     * minimalPrice
     * overallFlexibility
     * overallServiceClass
     * overallTravellClass
2. The number of passenger with their type and potentially the list of their reduction cards. 
2. The number of Legs with their TrainID, O&D info 
2. For each offer part (depending on its type)
     * Generic (as part of the AbstractOfferParts)


## Suggested Validations per step
### Consistency betweem Offer summary info and offersparts on
* Price : The Overall price should  higher or egal to the sum of the Offer part.
* Flexibility : 
    * Full Flexible : Only of all offer parts are Full flexible, otherwise the over is semi flexible
    * Semi Flexible : If all offer parts have different flexibility
    * Non Fexible: Only if all offerpart are non flexibles
* Travel Class : In some cases the travel class of a short leg is lower than the longer one. The Railway could decide to use the Travel class of the longest leg (`need to check if travel class can be flagged as mixed for exemple if trip is based on 2 segments equivalent in duration one in 1st, one in second"`
          * OfferMode
          * Products : using the ProductID used : could be one for all legs of the offer or different products per legs.
          * Trip Legs linked to the admission (could be more than one)
          * Price
          * Refundable
          * Exchangeable
     * ADMISSION
          * Business type for Admission
               * NRT (Non Reserved Ticket) : Open ticket that can be used on any trains at any dates/hour for the trip. We can consider that an ADMISSION is an NRT if the parameter isTrainBound and the parameter includedReservation are not used.
               * TLT (Train Link Ticket) : The travel must take a dedicated train at a dedicated date and hour, but it is not mandatory to reserve a physical seat on the train. ADMISSION is an TLT if the parameter isTrainBound is set and the parameter includedReservation are not used.
               * IRT (Integrated Reservation Ticket) : The travel must take a dedicated train at a dedicated date and hour and must have a physical seat reserved. ADMISSION is an IRT if the parameter isTrainBound is set and the parameter includedReservation are set.
               * To be checked : During summer period, DB force the travel to book a seat on international destination but still selling NRT ticket. Meaning you can travel whenever you want, but you need to reserve a seat. An open point on how it is modeled (useing ReservationRequired parameter ?)
          * the relation to reservations should be checked:
![OSDM Reservation structure](https://github.com/UnionInternationalCheminsdeFer/OSDM-testing/blob/master/images/logo/Offer_Reservation%20checks.png)
          * prebookingUntil should be in the future
          * the relation to ancillaries should be checked:
![OSDM Ancillarie structure](https://github.com/UnionInternationalCheminsdeFer/OSDM-testing/blob/master/images/logo/Offer_Ancillary%20checks.png)
          * feeRefs: is present the referenced fee should also be there
     * RESERVATION
          * Number of availables places (availablePlaces) but availablePlaces is optonal, it is rarely used
          * NumberOfPrivateCompartments
          * availablePlacePreferences: should be provided
          * feeRefs: is present the referenced fee should also be there
          * ancillaries: if referenced in reservation the ancillary should be present
 
     * ANCILLARY
          * Category
          * Type
          * feeRefs: is present the referenced fee should also be there