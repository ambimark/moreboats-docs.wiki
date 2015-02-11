## Tech

Moreboats uses MongoDB schema-less document database to store information about boats. MongoDB accepts and returns documents in JSON format. 

## Boat Model

The complete structure of the current Boat document is enlisted below.

```
{
	_id: { type: Number, required: true, index: { unique: true }},
	originId: { type: String }, // original dealer boat id.

	userId: { type: Number },
	dealerId: { type: Number },

	category: { type: String, enum: enums.boatCategories.names, required: true },
	type: { type: String, enum: enums.boatTypes.names, required: true },
	customType: { type: String, trim: true },
	make: { type: String, trim: true, required: true },
	model: { type: String, trim: true },
	year: { type: Number, required: true },
	condition: { type: String, enum: enums.boatConditions.names, default: enums.boatConditions.enum.used },

	// hull identification number
	hin: { type: String, trim: true },
	stock: { type: String, trim: true },
	status: { type: String, enum: enums.salesStatus.names, default: enums.salesStatus.enum.active },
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

	sections: [
		{
			header: { type: String, trim: true, required: true },
			body: { type: String, trim: true, required: true },
			seq: { type: Number }
		}
	],

	engines: [ EngineModel.schema ],

	price: { type: Number },
	currency: { type: String, default: 'USD' },
	hidePrice: { type: Boolean, default: false },

	priceSold: { type: Number },
	currencySold: { type: String, default: 'USD' },
	dateSold: { type: Date, default: Date.now },

	priceHistory: [
		{
			price: { type: Number, required: true },
			currency: { type: String, required: true },
			dateCreated: { type: Date, default: Date.now }
		}
	],

	address: AddressModel.schema,
	originAddress: { type: String, trim: true },

	images: [ ImageModel.schema ],
	imagesToDelete: [ ImageModel.schema ], // temporary field for images that needed to be deleted from CDN

	dateCreated: { type: Date, default: Date.now }, // date items was created in database.
	dateUpdated: { type: Date, default: Date.now }, // date item was updated in database.
	dateReceived: { type: Date }, // date item will be or was received into seller inventory.
	dateModified: { type: Date }  // date item was last modified by seller.
}