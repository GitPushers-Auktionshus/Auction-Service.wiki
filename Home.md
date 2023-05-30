# Auction-Service Dokumentation

**Auction-service** håndterer auktionerne i vores auktionshus. Herunder at tilføje både bud og kommentarer. Man kan tilgå servicen igennem Nginx-servicen som ruter den igennem port 4000: `localhost:4000/auctionService/`

## API Endpoints

### [PUT] /auctionService/[addBid](https://github.com/GitPushers-Auktionshus/Auction-Service/blob/3450a166523e23847fa0f02021c49ef8a74b3c47/AuctionServiceAPI/Controllers/AuctionServiceController.cs#LL28C1-L29C1)

Kræver authorization. 

Tilføjer et bud til databasen.

Modtager et JSON-dokument med denne format:
```
{
	"Price": int,
	"BidderID": "string",
	"AuctionID": "string"
}
```

### [PUT] /auctionService/[addComment](https://github.com/GitPushers-Auktionshus/Auction-Service/blob/3450a166523e23847fa0f02021c49ef8a74b3c47/AuctionServiceAPI/Controllers/AuctionServiceController.cs#LL50C25-L50C25)

Kræver authorization. 

Tilføjer en kommentar til auktionen. 

Modtager et JSON-dokument med denne format:
```
{
	"UserID": "string",
	"Message": "string",
	"AuctionID": "string"
}
```


