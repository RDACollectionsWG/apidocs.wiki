#### Service features
 * providesCollectionPids (boolean)
 * collectionPidProviderType (string)
 * enforcesAccess (boolean)
 * supportsPagination (boolean)
 * asynchronousActions (boolean)
 * ruleBasedGeneration (boolean)
 * maxExpansionDepth (integer, 0 means not at all, -1 means infinitely)
 * providesVersioning (boolean, will be false, we won't define what the implication is for the api)
 * supportsCollectionOperations
 	* *findMatch*
 	* *intersection*
 	* *union*
 	* *flatten*
 * supportedModelTypes (string array - list of supported model types)
 
#### Collection properties
 * ownership (string - controlled vocab)
 * license (string - controlled vocab)
 * modelType (string - controlled vocab)
 * hasAccessRestrictions (boolean)
 * memberOf (uri)
 * descriptionOntology (uri)

#### Collection capabilities
 * isOrdered
	* *w/ Random access or append/prepend*
 * supportsRoles
 * membershipIsMutable
 * metaDataIsMutable
 * maxDepth
	* *implies recursiveness*
	* *flag for full recursiveness*
        * BMA NOTE: Tobias suggestions moving to service feature rather than as a collection capability. That's what the API currently shows.
 * *isHomogenous*
	* *withType*
 * *maxLength*
	
#### Item mapping functions
* role
	* *default/canonical item*
	* *categories*
	* *multiples roles per item?*
	* *should roles be just unary relations?*
	* *or allow binary or 1:N relations?*
* index
* *dateAdded*


### Possible Future Extension Points
#### Service Features
* providesMemberPids
* memberPidProviderType
* hasItemStore
 	* local/remote
 	* for \<types\>