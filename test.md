```json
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
SCENARIO SOLUTION DE SCRIPTION
Title: SCENARIO SOLUTION DESCRIPTION Date: 05 July 2024
Issue: 1.0
ALTEN confidentiality level: C2 – RESTRICTED Customer confidentiality level: C2 - RESTRICTED Page 6 of 15
CONFIDENTIAL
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