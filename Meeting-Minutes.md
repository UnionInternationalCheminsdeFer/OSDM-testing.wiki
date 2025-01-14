# Meeting Minutes

## 2025-01-14

* Data file being finalized
* Sqills has Version header to select 3.0 or 3.4 on sandbox
* Booking externalRef to allow empty value
* Multi-pax requests are already supported, need more validations if there are more age/discound groups of passengers
* prototype of JSON Schema presented; when data file format is stable, validation will be integrated to scenarios using native support of Postman

## 2025-01-07

* Patrick tested ChatGPT for code review, feedback provided to developers to be used or discarded
* data file - document format on testing.osdm.io, possibly JSON Schema
* data file must usage must distinguish null and undefined properties
* provide Anthony with trip search examples for maximal number of legs
* night train testing - need input from RUs

## 2024-05-11

Josef trying to catch Tim ASAP to deliver changes on data_file
Alten will deliver scenarios without changes not to be delayed

OTST_TS_OB_BOOK_01
flexibility - configurable by data_file in scenario section, but must default to "not set" - take first of offers. Also it is not used in request, only response is filtered by it.

OTST_TS_OB_OFER_01
Anthony fixing corner case issue

Bileto working on removal requirement to use place-map before post booking to align with Sqills default steps.

OTST_TS_SNCF_PAX_INFO_UPD
Anthony started work - testing with postman on real data.

OTST_TI_FULFILLMENT_Enhancement
Waiting for data_file changes.
Suggestion to check that offer parts are exchangable or fail.

Bileto - check feasibility of basic Exchange Flow support for sandbox.

Josef provides Anthony with trip specification for multi-leg trip

## 2024-09-24

* #4 file format proposal reviewed and agreed
* #10 TripId in offers API will not be tested for now
* #18 and #21 are duplicates - check with tech group how the API provider should work with properties that doesn't accept for passenger. If providers can ignore the values, scenario needs to be configurable what properties should be sent.

## 2024-09-17

- All issues must be created via Issues section of github repository. project board doesn't allow issue addition. Linking to the project board is now restricted to admins, will be investigated separately.
- First scenarions: Patrick will send email with summary how to check prices of refundoffer and booking (parts)/fulfillments
- We need SFR for #4 new data file format, then refund scenarios can be updated

## 2024-09-03

Giorgio Biasutto (IBM, Trenitalia) and Nicolas Auneau (SNCF) introduced to the group.

Presentation of current status of https://testing.osdm.io - now there is description of formal process.

Presentation of Github Project and Issues.

TODO Josef - "how to request new scenario" write on website

- issues
- include description
- correct project
- label scenario

TODO template of SFR to wiki

TODO Anthony to sync the SFR, SSD for Refund in wiki, upload original PDF documents as well.

Josef presented #4 and need to work with scenario types.

NRT, TLT, IRT will be tested in separate scenarios, maybe using ReservationRelations in offer part and offersearchcriteria.



