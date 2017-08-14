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