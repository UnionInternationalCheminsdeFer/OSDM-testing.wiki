```mermaid
classDiagram
class OfferSummary

class Offer

OfferSummary : Price minimalPrice

Offer: OfferSummary offerSummary

Offer --o OfferSummary : offerSummary
```