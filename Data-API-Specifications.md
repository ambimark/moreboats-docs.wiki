## How To Start

In order to start using Moreboats data API you'll need API token. Contact us @ support@moreboats.com to obtain one.

## Specs

#### Format
Moreboats data API accepts and returns data in JSON format. Our API follow official JSON API specification. You can check full JSON API spec [here](http://jsonapi.org).

#### Headers
Clients MUST send all JSON API data in request documents with the header `Content-Type: application/vnd.api+json` without any media type parameters.

Server will send all JSON API data in response documents with the header `Content-Type: application/vnd.api+json` without any media type parameters.

#### JSON document structure
A client document MUST contain the following top-level member: 
- `data:` the document's "primary data"

A server response document will contain one of the following top-level members:
- `data:` the document's "primary data"
- `errors:` an array of error objects

A server response document may contain links top level member which primarily used for pagination links:
- `links:` a links object related to the primary data.

#### Pagination links

Pagination links will appear in the `links` top level member that corresponds to a collection. The following keys will be used for pagination links:

- `self:` the current page of data
- `first:` the first page of data
- `last:` the last page of data
- `prev:` the previous page of data
- `next:` the next page of data

Keys either will be omitted or have a null value to indicate that a particular link is unavailable.

## Endpoint

```
https://data.moreboats.com/api/v1/:client-token
```

## Working with inventory

### Adding new listings

```
POST https://data.moreboats.com/api/v1/:client-token
``` 

To add new listing client MUST issue a `POST` request. The body of the request should include array of new boats in JSON format described in details above. All [required](#required-fields) fields MUST be provided for each boat.

`Note:` If boat already exists it will be updated.

#### Example 
```
data:[  
   {  
      id:1000,
      category:'Sail',
      type:'Power',
      make:'Sea Ray',
      year:2010,
      loa:26,
      address:{  
         city:'Miami',
         country:'USA'
      }
   },
   ...
]
```

### Updating existing listings

```
PUT https://data.moreboats.com/api/v1/:client-token
```

To update existing listing(s) client MUST issue a `PUT` request. The body of the request should include array of existing boats in JSON format described in details above. The only required field for each boat is `id`.

#### Example

For example if you want to update just a status or a price boat object would be as simple as:

```
{  
   data:[  
      {  
         id:1000,
         status:'Inactive'
      },
      {  
         id:1001,
         price:10000
      },
      {  
         id:1002,
         status:'Sold',
         priceSold:12000
      },
      ...
   ]
}
```

### Response

For each request server will provide top level `data` and `error` objects. 

`Data` object will contain all listings `ids` which has been successfully processed. `Error` object will be returned as an array keyed by errors. 

#### Response example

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
         status:200,
         code:'warning',
         detail:'Missing images'
      },
      {  
         id:1005,
         status:200,
         code:'warning',
         detail:'Images provider in low resolution and not processed, minimum image size is 640x400'
      }
   ]
}
``` 

## Updating Your Inventory via GET

You can provide JSON data via your own endpoint. Moreboats platform will GET data from your endpoint based on a schedule and update your listings. JSON format is the same as for the POST request.

## Boat Model

#### Required Fields

```
id  
category  
type  
make  
year  
loa  
address.city  
address.country  || address.countryAbbr  
```

#### Model

The complete structure of the current Boat Model is listed below. The model uses one of the pre-defined values for fields ```category```, ```type```, ```condition```, ```status```, ```engine.type```, ```engine.fuel```. These values also listed below.

```
{
	id: { type: String, required: true },
	category: { type: String, required: true },
	type: { type: String, required: true },
	customType: { type: String },
	make: { type: String, required: true },
	model: { type: String },
	year: { type: Number, required: true },
	condition: { type: String },

	// hull identification number
	hin: { type: String },
	stock: { type: String },
	status: { type: String },
	// Indicates if an item is available for co-brokerage (i.e. another broker can attempt to sell the item).
	co_op: { type: Boolean },
	// Indicates who has the right to sell the item. An example, A central boat means that the boat-owner has contacted a single broker.
	// If the boat is non-central, then the boat has been listed with more than one broker.
	central: { type: Boolean },

	loa: { type: Number, required: true },
	loaFeet: { type: String }, // for full text search
	beam: { type: Number },
	passengers: { type: Number },
	description: { type: String, trim: true },

	// Sections provide convenient way to describe different boat areas and specifications
	// e.g. Accommodations, Equipment, Galley etc. 
	sections: [
		{
			header: { type: String },
			body: { type: String },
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
	currency: { type: String, default: 'USD' },
	hidePrice: { type: Boolean, default: false },

	priceSold: { type: Number },
	currencySold: { type: String, default: 'USD' },
	dateSold: { type: Date },

	address: {
		street: { type: String },
		city: { type: String },
		state: { type: String },
		stateAbbr: { type: String },
		zip: { type: String },
		country: { type: String },
		countryAbbr: { type: String }
	},

	images: [ 
		seq: { type: Number },
		caption: { type: String, trim: true },
		url: { type: String }, 
		width: { type: Number },
		height: { type: Number },
		dateModified: { type: Date } 
	],

	dateReceived: { type: Date }, // date item will be or was received into seller inventory
	dateModified: { type: Date }  // date item was last modified by seller
}
```

#### Category Values

Category values are very close match to MATES specs (STAR 5.4.4)

```
Power
Sail
Fishing
Personal Water Craft
Small Boats
Commercial
```

#### Type Values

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

#### Condition Values
```
New
Used
```

#### Status Values
```
Active
Inactive
Sold
```

#### Engine Type Values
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

## Contact Us

If you have any questions (e.g. want a custom solution) please contact us @ [support@moreboats.com](mailto:support@moreboats.com)