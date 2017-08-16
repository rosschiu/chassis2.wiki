```javascript
import { Mongo } from 'meteor/mongo';
import { Meteor } from 'meteor/meteor';

import { SimpleSchema } from 'meteor/aldeed:simple-schema';
import { ValidatedMethod } from 'meteor/mdg:validated-method';

import { CallPromiseMixin } from 'meteor/didericis:callpromise-mixin';

const Business = new Mongo.Collection('business');

export const BusinessSchema = {

}

export const BusinessView = {

};

const publishSpec = [
	{ 'name': 'business.ALL', 'filter': {}}
];

Business.attachSchema(new SimpleSchema(BusinessSchema));

//Following mainly for admin, user functions should not need to call these
export const newBusiness  

export const updateBusiness

export const deleteBusiness

export const downloadBusiness

export const qtyBusiness

//This is the standard boilerplate to publish the list specified in "publishSpec"
if (Meteor.isServer) {
	publishSpec.forEach((spec) => {
		Meteor.publish(spec.name, function(args) {
			let lim = 65535
			if (args.limit === undefined) { }
			else { lim = (args.limit > 65535) ? 65535 : args.limit }
			const f = Object.assign({}, spec.filter, args.filter);
			return Business.find(f, { sort: args.sort, limit: lim } );
		});
	});


	Meteor.publish('business.getBusiness', ...) //This is mainly for admin
}

export const businessList //This is for autocomplete.

export default Business;
```