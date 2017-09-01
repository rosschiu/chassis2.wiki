Standard DocLoad that also use by admin module

```javascript
<DocLoad1

	table={store.table}
	mode={store.docMode}
	docId={store.docId}
	rolesAllowed={['system.admin']}
	includeFields={['docNum', 'user', 'createAt', 'content.$.amt', 'content.$.COA']}
	docListPath={'/claims/ClaimTest/'}

	setShowCommonDialog={this.props.setShowCommonDialog}
	setCommonDialogMsg={this.props.setCommonDialogMsg}
	setShowSnackBar={this.props.setShowSnackBar}
	setSnackBarMsg={this.props.setSnackBarMsg}
	setSnackBarAction={this.props.setSnackBarAction}
/>
```

### includeFields:
If autocomplete is to be included, need to make sure underlying fields also included, otherwise changeDoc will remove wrong fields from store.fields and store.subTableFields.

Beware the array of field names should be kept in a store and be referenced, otherwise may lead to infinite render loop

### customFields:
Normally DocLoad1 will create its own mobX DocLoad_store instance.
But if provide customFields, likely the custom field will make use of values inside the store, therefore DocLoad1 will also accept a store from parent.

Note: DocLoad1.componentWillReceiveProps will not consider the DocLoad1_store, thus even at parent level, never create a new store, otherwise parent and custom fields will be referencing to a different store than DocLoad1.

# Job of parent:
- Create a store with tableHandle
- Pass parameters to DocLoad1

# Job of DocLoad:
- Accept the store
- Update with store.changeDoc with all new props