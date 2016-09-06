1. Get all collections which adhere to a specific model type, and containing a specific datatype:
```
curl -X GET --header "Accept: application/json" "https://api.example.org/v1/collections?filter_by_modeltype=HANDLE_FOR_COLLECTION_MODELTYPE&filter_by_datatype=HANDLE_FOR_DATATYPE"
```

```
{
  "contents": [
    {
      "pid": "urn:cts:latinLit",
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
        "model": "HANDLE_FOR_COLLECTION_MODELTYPE",
        "hasAccessRestrictions": false,
        "memberOf": [],
        "siblings": {
          "next": {},
          "previous": {}
        },
        "descriptionOntology": "http://homermultitext.org/rdfvocab/cts"
      },
      "description": {}
    },
   {
      "pid": "urn:cts:greekLit",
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

3. Add a new item to a collection

```
curl -X POST --header "Content-Type: application/json" --header "Accept: application/json" -d "{
  \"pid\": \"urn:cts:latinLit:phi0003\",
  \"capabilities\": {
    \"isOrdered\": false,
    \"supportsRoles\": false,
    \"membershipIsMutable\": true,
    \"metadataIsMutable\": true,
    \"maxDepth\": 0
  },
  \"properties\": {
    \"ownership\": {
      \"owner\": [
        \"Perseus Digital Library\"
      ]
    },
    \"license\": \"https://creativecommons.org/licenses/by-sa/3.0/\",
\"model\": \"HANDLE_FOR_COLLECTION_MODELTYPE\",
    \"hasAccessRestrictions\": false,
    \"memberOf\": [],
    \"siblings\": {
      \"next\": {},
      \"previous\": {}
    },
    \"descriptionOntology\": \"http://homermultitext.org/rdfvocab/textgroup\"
  },
  \"description\": {}
}" "https://api.example.org/v1/collections"
```

```
201 CREATED
```

