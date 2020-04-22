# Draft v1.1.0
> Note: this is a draft specification and considered a live document at this point. Please check back frequently for the latest updates. 

## How To Start

In order to start using Moreboats data API you'll need: 
- API access token (sandbox and production)
- Whitelist your server IP address in order to access our endpoint
- `accountId` in our system
 
## Format
Moreboats data API accepts and returns data in `JSON` format.

## API Access Token
When you sign up for an account, you are given an access token. You authenticate with the Moreboats.com API by providing API access token in the request Authorization header.

Never share your secret keys. Keep them guarded and secure.

## Headers
```
Authorization: Bearer <token>
Content-Type: application/json
```

Server will send all JSON API data in response documents with the header 
```
Content-Type: application/json
```

## JSON document structure

#### Client JSON document structure
A client document MUST contain the following top-level member: 
- `data:` the document's "primary data"

#### Server response JSON document structure
A server response document will contain one of the following top-level members:
- `data:` the document's "primary data"
- `errors:` an array of error objects

## Endpoints

### Sandbox
```
https://sandbox.feeds.moreboats.com/api/v1/boats
```
### Production
```
https://feeds.moreboats.com/api/v1/boats
```

## Updating inventory

> Important: To increase performance and reduce the load on servers we recommend to send requests in chunks of 100 boats at a time. 

### Adding new listings

- Request type: `POST`
- Request URL: see [Endpoints](https://github.com/ambimark/moreboats-docs/wiki/Data-API-Specifications#endpoints) section
- Request headers: see [Headers](https://github.com/ambimark/moreboats-docs/wiki/Data-API-Specifications#headers) section

To add new listing client MUST issue a `POST` request. The body of the request should include array of new boats in JSON format described in details in this document. 

A minimum set of [required](#required-fields) fields MUST be provided for each boat. We do encourage to provide as much information as possible for each boat.

#### Payload Example 
```
data:[  
   {  
      id: 1000,
      accountId: 123456,
      category: 'Power',
      type: 'Cruisers',
      make: 'Sea Ray',
      year: 2010,
      loaInches: 312,
      address:{  
         city:'Miami',
         country: 'USA'
      },
      description: 'Boat description',
      images: [ seq: 1, url: 'https://cdn.com/image.jpg' ]
   },
   ...
]
```

### Updating existing listings

- Request type: `PUT`
- Request URL: see [Endpoints](https://github.com/ambimark/moreboats-docs/wiki/Data-API-Specifications#endpoints) section
- Request headers: see [Headers](https://github.com/ambimark/moreboats-docs/wiki/Data-API-Specifications/_edit#headers) section

To update existing listing(s) client MUST issue a `PUT` request. The body of the request should include array of existing boat ids with fields to update in JSON format described in details in this document. 

#### Example

To update boat `price`:

```
{  
   data:[  
      {  
         id:1001,
         accountId: 123456,
         price: 10000,
         currency: 'USD'
      }
  ]
}
```

To update boat `status`:

```
{  
   data:[ 
      {  
         id: 1002,
         accountId: 123456,
         status: 'Sold',
         priceSold: 12000,
         currencySold: 'USD',
         dateSold: '2016-03-19T05:54:01Z'
      }   
  ]
}
```

### Server response

For each `POST` or `PUT` request server will provide a response with at least one top level object `data` and `errors`. 

`data` object will be returned as an array of all listings `ids` which has been successfully processed. `errors` object will be returned as an array of errors or warnings. 

#### Inventory update response example

```
{  
   data:[  
      {  
         id:1000
      },
      {  
         id:1001
      },
      {  
         id:1002
      }
   ],
   errors:[  
      {  
         id: 1003,
         code: 400,
         message: 'Field loaInches is required'
      },
      {  
         id: 1004,
         code: 400,
         message: 'Status field must be one of : ["Active", "Inactive", "Sold"]'
      }
   ]
}
``` 

## Boat Object Schema

#### Required fields `POST` request

```
id  
accountId
category  
description
loaInches
make
type  
year  

address.city  
address.country

images[0].url
```

#### Required fields `PUT` request

```
id  
accountId
```

#### Complete boat object schema

The complete structure of the current Boat Object Schema is listed below. The model uses one of the pre-defined values for fields `category`, `type`, `condition`, `status`, `engine.type`, `engine.fuel`, `hullMaterial`. The list of valid values for these fields provided below.

```
{
  id: { type: Number, required: true },

  accountId: { type: Number, required: true },
  category: { type: Enum, required: true },
  description: { type: String, required: true },
  loaInches: { type: Number, required: true },
  make: { type: String, required: true },
  type: { type: Enum, required: true },
  year: { type: Number, required: true },

  price: { type: Number },
  currency: { type: String, length: 3, default: 'USD' },
  hidePrice: { type: Boolean, default: false },

  priceSold: { type: Number },
  currencySold: { type: String, length: 3 },
  dateSold: { type: Date },

  beamInches: { type: Number },
  central: { type: Boolean },
  co_op: { type: Boolean },
  condition: { type: Enum },
  hin: { type: String },
  model: { type: String },
  status: { type: Enum },
  stock: { type: String },

  address: {
    city: { type: String, required: true },
    country: { type: String, required: true },
    state: { type: String },
    street: { type: String },
    zip: { type: String }
  },

  engines: [{
    make: { type: String },
    model: { type: String },
    type: { type: Enum },
    fuel: { type: Enum },
    hours: { type: Number },
    year: { type: Number },
    prop: { type: String },
    hp: { type: Number }
  }], 
      
  images: [{
    seq: { type: Number },
    caption: { type: String },
    url: { type: String, required: true },
    width: { type: Number },
    height: { type: Number },
    dateModified: { type: Date }
  }],
    
  sections: [{
    seq: { type: Number },
    header: { type: String, required: true },
    body: { type: String, required: true }
  }],

  cabinCount: { type: Number },
  crewCabinCount: { type: Number },
  crewMessCount: { type: Number },
  crewSleepCount: { type: Number },
  cruiseSpeedKnots: { type: Number }, // knots
  designer: { type: String },
  doubleBerthCount: { type: Number },
  flag: { type: String },  
  freshWaterCapacityGallons: { type: Number },  	 
  fuelTankCapacityGallons: { type: Number },
  grossTonnage: { type: Number },
  headCount: { type: Number },
  holdingTankCapacityGallons: { type: Number },
  kingBerthCount: { type: Number },
  maxDraftInches: { type: Number },
  maxSpeedKnots: { type: Number },
  minDraftInches: { type: Number },
  queenBerthCount: { type: Number },
  rangeNMI: { type: Number },
  saleInUSWaters: { type: Boolean },
  singleBerthCount: { type: Number },
  sleepCount: { type: Number },
  stabilizers: { type: Boolean },

  dateReceived: { type: Date }, // date item was received into seller inventory
  dateModified: { type: Date }  // date item was last modified by seller.
}
```

#### Enum: `category`

```
Power
Sail
Fishing
Personal Water Craft
Small Boats
Commercial
```

#### Enum: `type`

```
Aft Cabin
Air Boat
Aluminum Fish Boats
Angler
Antique and Classics
Barge
Bass Boats
Bay Boats
Beach Catamarans
Bluewater Fishing
Bowrider
Canoe
Cargo Ship
Catamaran
Center Cockpit
Center Consoles
Charter
Combination Carrier
Commercial Boats
Container Ship
Convertible Boats
Crabber
Crew
Cruise Ship
Cruisers
Cuddy Cabin
Cutter
Daysailers
Deck Boats
Deck Saloon
Dinghies
Dive Boat
Dory
Downeast
Dragger
Dredger
Dual Console
Duck Boat
Express Cruiser
Ferry
Fire Boat
Flats Boats
Floatel
Floating Dry Dock
Flybridge
Folding Boat
Freshwater Fishing
Gulet
High Performance Boats
House Boats
Hover Craft
Hydrofoil
Hydroplane
Ice Breaker
Inflatables
Jet Boats
Jon Boats
Kayak
Ketch
Landing Craft
Life Boat
Lobster Boat
Longliner
Mega Yachts
Motor Barge
Motor Yachts
Motorsailers
Multi-Hulls
Narrow Boat
Passenger
Patrol Boat
Personal Watercraft
Pilot Boat
Pilothouse
Platform Barge
Pontoon Boats
Power Catamarans
Power Cruisers
Processor
Racers
Racers and Cruisers
Rescue Boat
Research Ship
Rigid Cabin Inflatable
Rigid Dive and Rescue Inflatable
Rigid Sports Inflatable
River Cruiser
Roll Up Inflatable
Rowing Shell
Runabouts
Sailing Barge
Saltwater Fishing
Schooner
Sea Kayak
Seiner
Side Console
Ski and Fish
Ski and Wakeboard Boats
Skiff
Sloop
Sports Cruiser
Sports Fishing Boats
Sternpicker
Submarine
Submersible
Supply Ship
Tanker
Tender
Trawlers
Trimaran
Troller
Tug
Tuna
Utility Boats
Walkarounds
Water Taxi
Yawl
```

#### Enum: `condition`
```
New
Used
```

#### Enum: `status`
```
Active
Inactive
Sold
```

#### Enum: `engine.type`
```
Inboard
Inboard/Outboard
Jet
Outboard
Outboard 2 Stroke
Outboard 4 Stroke
Stern Drive
V Drive
Electric
```

#### Enum: `engine.fuel`
```
diesel
premium unleaded
unleaded
natural gas
electric
ethanol
propane
hybrid
liquid propane gas
dual fuel
```

#### Enum: `hullMaterial`

```
Aluminum
Carbon Fiber
Cold-Molded
Composite
Ferro Cement
Fiberglass
Hypalon
Other
PVC
Roplene
Rubber
Steel
Wood
```