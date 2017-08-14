    <DocList1
						cardTitle='所有報銷'
						table='claims'
						query='claims.ALL'
						rolesAllowed={['system.admin']}
						includeFields={['docNum', 'userId', 'createAt']}
						initLimit={10}
						allowMultiSelect={false}
						allowDownload={true}
						allowDownloadAll={false}
						allowNewDoc={true}
						docLoadPath={'/claims/ClaimTest/'}
						setShowCommonDialog={this.props.setShowCommonDialog}
						setCommonDialogMsg={this.props.setCommonDialogMsg}
						setShowSnackBar={this.props.setShowSnackBar}
						setSnackBarMsg={this.props.setSnackBarMsg}
						setSnackBarAction={this.props.setSnackBarAction}
					/>
