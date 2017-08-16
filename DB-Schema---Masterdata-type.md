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

export const newBusiness 

export const updateBusiness

export const deleteBusiness = new ValidatedMethod({
	name: 'Business.deleteBusiness',
	mixins:  [LoggedInMixin, CallPromiseMixin],
	checkRoles: {
		roles: ['system.admin'],
		rolesError: { error: 'accessDenied', message: '用戶權限不足'}
	},
	checkLoggedInError: { error: 'notLoggedIn', message: '用戶未有登入'},
	validate() {},
	run(args) {
		if (Meteor.isServer) {
			try {
				const a= Business.remove(args);
				return '移除了'+a+'張文件';
			 }
			catch(err) { throw new Meteor.Error('delete-failed', err.message) }
		}
	}
});

export const downloadBusiness = new ValidatedMethod({
	name: 'Business.downloadBusiness',
	mixins:  [LoggedInMixin, CallPromiseMixin],
	checkLoggedInError: { error: 'notLoggedIn', message: '用戶未有登入'},
	validate() {},
	run({query, filter}) {
		if (Meteor.isServer) {
			try { return Business.find(Object.assign({}, publishSpec.find((i) => { return i.name===query }).filter, filter)).fetch() }
			catch(err) { throw new Meteor.Error('download-failed', err.message) }
		}
	}
});

export const qtyBusiness = new ValidatedMethod({
	name: 'Business.qtyBusiness',
	mixins:  [LoggedInMixin, CallPromiseMixin],
	checkLoggedInError: { error: 'notLoggedIn', message: '用戶未有登入'},
	validate() {},
	run({query, filter}) {
		if (Meteor.isServer) {
			try { return Business.find(Object.assign({}, publishSpec.find((i) => { return i.name===query }).filter, filter)).count() }
			catch(err) { throw new Meteor.Error('qty-failed', err.message) }
		}
	}
});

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

	Meteor.publish('business.getBusiness', function(docId) {
		const d_cursor = Business.find({_id: docId});
		if (Roles.userIsInRole(this.userId, 'system.admin')) { return d_cursor }
		else { throw new Meteor.Error('accessDenied', '用戶權限不足 @ business.getBusiness, requester: '+this.userId) }
	});
}

export const businessList = new ValidatedMethod({
	name: 'business.list',
	mixins:  [LoggedInMixin, CallPromiseMixin],
	checkLoggedInError: {
		error: 'notLoggedIn',
		message: '用戶未有登入'
	},
	validate() { },
	run() {
		if (Meteor.isServer) {
			try { return Business.find({isActive: true}, {fields: {"code": 1}}).fetch() }
			catch(err) { throw new Meteor.Error('list-fetch-failed', err.message) }
		}
	}
});

export default Business;
```