# Description
The scenario will request offers based on the parameters set in the Trip file (Date hour of departure, O&D, Passenger type, etc..;)
Not knowing the type of offer sent back, the scenario will nalyse the response to provide information on the number of offers provided in the "OfferCollectionResponse"
And for the offer that will be selected for the next step of the scenario, display in the report information about the offer for the tester to know what he validated using those Trip parameters.
The Offer minimum elements to be displayed are 
1. The Offer summary information 
     * minimalPrice
     * overallFlexibility
     * overallServiceClass
     * overallTravellClass
2. For each offer part (depending on its type)
     * ADMISSION
             * Business type for Admission
                  * NRT (Non Reserved Ticket) : Open ticket that can be used on any trains at any dates/hour for the trip. We can cnsider that an ADMISSION is an NRT if the parameter isTrainBound and the parameter includedReservation are not used.
                  * TLT (Train Link Ticket) : The travel must take a dedicated train at a dedicated date and hour, but it is not mandatory to reserve a physical seat on the train. ADMISSION is an TLT if the parameter isTrainBound is set and the parameter includedReservation are not used.
                  * IRT (Integrated Reservation Ticket) : The travel must take a dedicated train at a dedicated date and hour and must have a physical seat reserved. ADMISSION is an IRT if the parameter isTrainBound is set and the parameter includedReservation are set.