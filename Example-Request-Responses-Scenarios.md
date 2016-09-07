1. Get all collections:
```
curl -X GET --header "Accept: application/json" "https://api.example.org/v1/collections
```

```
{
  "contents": [
    {
      "pid": "20.5000.999/perseus.grctb",
      "capabilities": {
        "isOrdered": false,
        "supportsRoles": true,
        "membershipIsMutable": true,
        "metadataIsMutable": true,
        "maxDepth": 0
      },
      "properties": {
        "ownership": {
          "owner": [
            "Perseus Digital Library"
          ]
        },
        "license": "https://creativecommons.org/licenses/by-sa/3.0/",
        "model": "20.5000.111/a2d1cdae060d561e877f",
        "hasAccessRestrictions": false,
        "memberOf": [],
        "siblings": {
          "next": {},
          "previous": {}
        },
        "descriptionOntology": "http://data.perseus.org/rdfvocab/CiteCollection"
      },
      "description": {
}
    },
   {
      "pid": "20000.",
      "capabilities": {
        "isOrdered": false,
        "supportsRoles": false,
        "membershipIsMutable": true,
        "metadataIsMutable": true,
        "maxDepth": 0
      },
      "properties": {
        "ownership": {
          "owner": [
            "Perseus Digital Library"
          ]
        },
        "license": "https://creativecommons.org/licenses/by-sa/3.0/",
        "model": "HANDLE_FOR_MODELTYPE",
        "hasAccessRestrictions": false,
        "memberOf": [],
        "siblings": {
          "next": {},
          "previous": {}
        },
        "descriptionOntology": "http://homermultitext.org/rdfvocab/cts"
      },
      "description": {}
    }
  ],
  "next_cursor": "",
  "prev_cursor": ""
}
```
2. Get the members of one of the returned collections

```
curl -X GET --header "Accept: application/json" "https://api.example.org/v1/collections/urn%3Acts%3AlatinLit/members"
```

```
{
  "contents": [
    {
      "id": "urn:cts:latinLit:phi0001",
      "location": "http://cts.perseids.org/api/cts/urn:cts:latinLit:phi0001",
      "datatype": "http://homermultitext.org/rdfvocab/textgroup",
      "model": "HANDLE_FOR_COLLECTION_MODELTYPE",
      "mappings": {}
    },
    { 
      "id": "urn:cts:latinLit:phi0002",
      "location": "http://cts.perseids.org/api/cts/urn:cts:latinLit:phi0002",
      "datatype": "http://homermultitext.org/rdfvocab/textgroup",
      "model": "HANDLE_FOR_COLLECTION_MODELTYPE",
      "mappings": {}
    }
  ],
  "next_cursor": "81fa6440-8ba2-4574-814f-e6fc5cec14be",
  "prev_cursor": ""
}
```

3. Add a new member to a collection

```
curl -X POST --header "Content-Type: application/json" --header "Accept: application/json" -d "{
  \"id\": \"urn:cts:latinLit:phi0003\",
  \"location\": \"http://cts.perseids.org/api/cts/urn:cts:latinLit:phi0003\",
  \"datatype\": \"http://homermultitext.org/rdfvocab/textgroup\",
  \"model\": \"HANDLE_FOR_COLLECTION_MODELTYPE\",
  \"mappings\": { }
}" "https://api.example.org/v1/collections/urn%3Acts%3AlatinLit/members"
```

```
201 CREATED
```

