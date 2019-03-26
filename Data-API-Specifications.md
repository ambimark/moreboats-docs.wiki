# Draft v0.1.1
> Note: this is a draft specification and considered a live document at this point. Please check back frequently for the latest updates. 

## How To Start

In order to start using Moreboats data API you'll need API token. Contact us @ support@moreboats.com to obtain one.

Also we'll need to whitelist your server IP address in order to access our endpoint.

## Format
Moreboats data API accepts and returns data in JSON format. Our API follow official JSON API specification. You can check full JSON API spec [here](http://jsonapi.org).

## API Key
When you sign up for an account, you are given a secret API key. You authenticate with the Moreboats.com API by providing the secret API key in the request Authorization header.

Never share your secret keys. Keep them guarded and secure.

## Headers
`Authorization: your_secret_api_key`

`Content-Type: application/json`

Server will send all JSON API data in response documents with the header `Content-Type: application/json`

## JSON document structure

#### Client JSON document structure
A client document MUST contain the following top-level member: 
- `data:` the document's "primary data"

#### Server response JSON document structure
A server response document will contain one of the following top-level members:
- `data:` the document's "primary data"
- `errors:` an array of error objects
- `links:` a links object related to the primary data

## Endpoint

```
https://data.moreboats.com/api/v1/boats
```

## Updating inventory

> Important: To increase performance and reduce the load on servers we recommend to send requests in chunks of 100 boats at a time. 

### Adding new listings

- Request type: `POST`
- Request URL: `https://data.moreboats.com/api/v1/boats`
- Request headers: see [Headers](https://github.com/ambimark/moreboats-docs/wiki/Data-API-Specifications/_edit#headers) section

To add new listing client MUST issue a `POST` request. The body of the request should include array of new boats in JSON format described in details above. 

A minimum set of [required](#required-fields) fields MUST be provided for each boat. We do encourage to provide as much information as possible for each boat and there is no limit on number of pictures you can provide.

#### Payload Example 
```
data:[  
   {  
      id: 1000,
      category: 'Power',
      type: 'Cruisers',
      make: 'Sea Ray',
      year: 2010,
      loaInches: 312,
      address:{  
         city:'Miami',
         isoCountry2Char: 'US'
      },
      description: 'Boat description',
      images: [ seq: 1, url: 'https://cdn.com/image.jpg' ]
   },
   ...
]
```

### Updating existing listings

- Request type: `PUT`
- Request URL: `https://data.moreboats.com/api/v1/boats`
- Request headers: see [Headers](https://github.com/ambimark/moreboats-docs/wiki/Data-API-Specifications/_edit#headers) section

To update existing listing(s) client MUST issue a `PUT` request. The body of the request should include array of existing boats in JSON format described in details above. 

#### Example

For example if you want to update just a status or a price boat object would be as simple as:

```
{  
   data:[  
      {  
         id: 1000,
         salesStatus: 'Inactive'
      },
      {  
         id:1001,
         price: 10000,
         isoCurrency3Char: 'USD'
      },
      {  
         id: 1002,
         salesStatus: 'Sold',
         priceSold: 12000,
         isoCurrency3CharSold: 'USD',
         dateSold: '2016-03-19T05:54:01Z'
      },
      ...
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
         id:1003,
         status:500,
         code:'error',
         detail:'Missing required field: loa'
      },
      {  
         id:1004,
         status:500,
         code:'error',
         detail:'Incorrect value for field: status. Possible values are "Active", "Inactive", "Sold"'
      },
      {  
         id:1005,
         status:200,
         code:'warning',
         detail:'Missing images'
      }
   ]
}
``` 

## Boat Model

#### Required fields

```
id  
category  
type  
make  
year  
loaInches  
address.city  
address.isoCountry2Char
description
images
```

#### Complete boat model

The complete structure of the current Boat Model is listed below. The model uses one of the pre-defined values for fields `category`, `type`, `condition`, `status`, `engine.type`, `engine.fuel`, `hullMaterial`. The list of valid values for these fields provided below.

```
{
	id: { type: Number, required: true, index: { unique: true }},

	accountId: { type: Number },

	category: { type: String, required: true },
	type: { type: String, required: true },
	make: { type: String, required: true },
	model: { type: String },
	year: { type: Number, required: true },
	condition: { type: String },

	hin: { type: String },
	stockNumber: { type: String },
	salesStatus: { type: String },
	
	// Indicates if an item is available for co-brokerage (i.e. another broker can attempt to sell the item).
	co_op: { type: Boolean },
	// Indicates who has the right to sell the item. An example, A central boat means that the boat-owner has contacted a single broker.
	// If the boat is non-central, then the boat has been listed with more than one broker.
	central: { type: Boolean },

	beamInches: { type: Number },
	loaInches: { type: Number, required: true },
 	maxDraftInches: { type: Number },	
	minDraftInches: { type: Number },

	description: { type: String },

	sections: [
		{
			header: { type: String, required: true },
			body: { type: String, required: true },
			seq: { type: Number }
		}
	],

	engines: [ {
		make: { type: String },
		model: { type: String },
		type: { type: String },
		fuel: { type: String },
		hours: { type: Number },
		year: { type: Number },
		prop: { type: String },
		hp: { type: Number }
	} ],

	price: { type: Number },
	isoCurrency3Char: { type: String, default: 'USD' },
	hidePrice: { type: Boolean, default: false },

	priceSold: { type: Number },
	isoCurrency3CharSold: { type: String },
	dateSold: { type: Date },

	address: {
		street: { type: String },
		city: { type: String },
		state: { type: String },
		zip: { type: String },
		isoCountry2Char: { type: String },
	},

	images: [ 
		seq: { type: Number },
		caption: { type: String },
		url: { type: String }, 
		width: { type: Number },
		height: { type: Number },
		dateModified: { type: Date } 
	],

	hullColor: { type: String },
	hullMaterial: { type: String },
	hullDesign: { type: String },

	cruiseSpeedKnots: { type: Number },
	maxSpeedKnots: { type: Number },

	freshWaterTankGallons: { type: Number },
	fuelTankGallons: { type: Number },
	holdingTankGallons: { type: Number },

	cabinCount: { type: Number },
	crewCabinCount: { type: Number },
	crewMessCount: { type: Number },
	crewSleepCount: { type: Number },
	doubleBerthCount: { type: Number },
	headCount: { type: Number },
	kingBerthCount: { type: Number },
	passengersCount: { type: Number },
	queenBerthCount: { type: Number },
	singleBerthCount: { type: Number },
	sleepCount: { type: Number },

	designer: { type: String },
	flag: { type: String },
	grossTonnage: { type: Number },
	rangeNmi: { type: Number },
	saleInUSWaters: { type: Boolean },
	stabilizers: { type: Boolean },

	dateReceived: { type: Date }, // date item will be or was received into seller inventory.
	dateModified: { type: Date },  // date item was last modified by seller.
}
```

#### Category values

Category values are very close match to MATES specs (STAR 5.4.4)

```
Power
Sail
Fishing
Personal Water Craft
Small Boats
Commercial
```

#### Type values

Type values are exact match to MATES specs (STAR 5.4.4)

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

#### Condition values
```
New
Used
```

#### salesStatus values
```
Active
Inactive
Sold
```

#### Engine type values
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

#### Engine Fuel Values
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

#### Hull material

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

## Contact Us

If you have any questions (e.g. want a custom solution) please contact us @ [support@moreboats.com](mailto:support@moreboats.com)