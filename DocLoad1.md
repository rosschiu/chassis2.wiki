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
If autocomplete is to be included, need to make sure underlying fields also included, otherwise changeDoc will remove wrong fields from store.fields and store.subTableFields