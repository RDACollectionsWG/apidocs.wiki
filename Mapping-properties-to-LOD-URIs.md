#### CollectionObject
*id* has type **String** and maps to `<http://purl.org/dc/terms/identifier>`<br>
*description* has type **String** and maps to `<http://purl.org/dc/terms/description>`<br>
*capabilities* has type **CollectionCapabilities** and maps to `<http://perseids.org/ns/rda/collections#hasCapabilities>`<br>
*properties* has type **CollectionProperties** and maps to `<http://perseids.org/ns/rda/collections#hasProperties>`<br>

#### CollectionCapabilities
*isOrdered* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#isOrdered>`<br>
*appendsToEnd* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#appendsToEnd>`<br>
*maxLength* has type **Integer** and maps to `<http://perseids.org/ns/rda/collections#maxLength>`<br>
*membershipIsMutable* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#membershipIsMutable>`<br>
*metadataIsMutable* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#metadataIsMutable>`<br>
*restrictedToType* has type **String** and maps to `<http://perseids.org/ns/rda/collections#restrictedToType>`<br>
*supportsRoles* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#supportsRole>`<br>

#### CollectionProperties
*modelType* has type **URI** and maps to `<http://perseids.org/ns/rda/collections#modelType>`<br>
*descriptionOntology* has type **URI** and maps to `<http://perseids.org/ns/rda/collections#descriptionOntology>`<br>
*memberOf* has type **[URI]** and maps to `<http://perseids.org/ns/rda/collections#memberOf>`<br>
*license* has type **String** and maps to `<http://purl.org/dc/terms/license>`<br>
*ownership* has type **String** and maps to `<http://purl.org/dc/terms/rightsHolder>`<br>
*hasAccessRestrictions* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#hasAccessRestrictions>`<br>

#### MemberItem
*id* has type **String** and maps to `<http://purl.org/dc/terms/identifier>`<br>
*location* has type **String** and maps to `<http://perseids.org/ns/rda/collections#location>`<br>
*datatype* has type **String** and maps to `<http://perseids.org/ns/rda/collections#datatype>`<br>
*ontology* has type **String** and maps to `<http://perseids.org/ns/rda/collections#ontology>`<br>
*mappings* has type **MemberItemMappings** and maps to `<http://perseids.org/ns/rda/collections#mappings>`<br>

#### MemberItemMappings
*role* has type **String** and maps to `<http://perseids.org/ns/rda/collections#role>`<br>
*index* has type **Integer** and maps to `<http://perseids.org/ns/rda/collections#index>`<br>
*dateAdded* has type **String** and maps to `<http://perseids.org/ns/rda/collections#dateAdded>`<br>

#### ServiceFeatures
*providesCollectionPids* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#providesCollectionPids>`<br>
*collectionPidProviderType* has type **String** and maps to `<http://perseids.org/ns/rda/collections#collectionPidProviderType>`<br>
*enforcesAccess* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#enforcesAccess>`<br>
*supportsPagination* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#supportsPagination>`<br>
*asynchronousActions* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#asynchronousActions>`<br>
*ruleBasedGeneration* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#ruleBasedGeneration>`<br>
*maxExpansionDepth* has type **Integer** and maps to `<http://perseids.org/ns/rda/collections#maxExpansionDepth>`<br>
*providesVersioning* has type **Boolean** and maps to `<http://perseids.org/ns/rda/collections#providesVersioning>`<br>
*supportedCollectionOperations* has type **[String]** and maps to `<http://perseids.org/ns/rda/collections#supportedCollectionOperations>`<br>
*supportedModelTypes* has type **[String]** and maps to `<http://perseids.org/ns/rda/collections#supportedModelTypes>`