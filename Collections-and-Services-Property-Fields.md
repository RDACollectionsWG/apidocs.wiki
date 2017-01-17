#### Service features
 * providesCollectionPids (boolean)
 * collectionPidProviderType (controlled vocabulary)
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
 * supportedModelTypes (list of supported model types)
 
#### Collection properties
 * ownership (controlled vocab)
 * license (controlled vocab)
 * modelType (controlled vocab)
 * hasAccessRestrictions (boolean)
 * memberOf (list of ids)
 * descriptionOntology (uri)

#### Collection capabilities
 * isOrdered
	* *w/ Random access or append/prepend*
        * *order vs. sorting - order is sequence of addition of members*
 * supportsRoles
	* *Boolean, enum, vocabulary, pointer?*
 * membershipIsMutable
 * metaDataIsMutable
	* *Boolean or list of mutable properties? Start out w/ boolean*
 * maxDepth
	* *implies recursiveness*
	* *flag for full recursiveness*
        * BMA NOTE: Tobias suggestions moving to service feature rather than as a collection capability. That's what the API currently shows.
 * *isHomogenous*
	* *withType*
 * *maxLength*
 * *appendsToEnd*
	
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