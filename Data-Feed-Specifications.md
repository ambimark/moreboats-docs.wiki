## Database

Moreboats uses MongoDB schema-less document database to store information about boats. MongoDB accepts and returns documents in JSON format. 

## Boat Model

The complete structure of the current Boat Model is listed below. The model uses one of the pre-defined values for fields ```category```, ```type```, ```condition```, ```status```, ```engine.type```, ```engine.fuel```. These values also listed below.

```
{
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

### Category Values

```
Power
Sail
Fishing
Personal Water Craft
Small Boats
Commercial
```