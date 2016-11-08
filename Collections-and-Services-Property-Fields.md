#### Service features
 * providesCollectionPids (boolean)
 * providesMemberPids (boolean)
 * pidProviderType (string)
 * enforcesAccess (boolean)
 * supportsPagination (boolean)
 * synchronousActions (boolean)
 * rulesBasedGeneration (boolean)
 * maxExpansionDepth (integer, 0 means not at all, -1 means infinitely)
 * *providesVersioning*
 * *allowsRecursiveness*
 	* *local/remote*
        * BMA QUESTION: can we merge this with maxExpansionDepth?
 * *hasItemStore*
 	* *local/remote*
 	* *for \<types\>*
 * *supportsSetOperations*
 	* *findMatch*
 	* *intersection*
 	* *union*
 	* *flatten*
 
#### Collection properties
 * ownership (string)
 * license (uri)
 * modelType (uri)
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