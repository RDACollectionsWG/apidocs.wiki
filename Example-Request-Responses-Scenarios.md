## Get all collections:
```
curl -X GET --header "Accept: application/json" "https://api.example.org/v1/collections
```

```
{
  "contents": [
    {
      "pid": "20.5000.999/perseus.grctb",
      "capabilities": {
        "isOrdered": true,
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
        "model": "20.5000.111/idfororderedcollectionmodeltype",
        "hasAccessRestrictions": false,
        "memberOf": [],
        "siblings": {
          "next": {},
          "previous": {}
        },
        "descriptionOntology": "http://www.homermultitext.org/cite/rdf/"
      },
      "description": {
        "http://www.homermultitext.org/cite/rdf/orderedBy": "urn",
        "http://www.homermultitext.org/cite/rdf/description": "Collection of Greek Treebank Data"
      }
    },
   {
      "pid": "20.5000.999/perseus.lattb",
      "capabilities": {
        "isOrdered": true,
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
        "model": "20.5000.111/idfororderedcollectionmodeltype",
        "hasAccessRestrictions": false,
        "memberOf": [],
        "siblings": {
          "next": {},
          "previous": {}
        },
        "descriptionOntology": "http://www.homermultitext.org/cite/rdf/"
      },
      "description": {
        "http://www.homermultitext.org/cite/rdf/orderedBy": "urn",
        "http://www.homermultitext.org/cite/rdf/description": "Collection of Latin Treebank Data"
      }
    },
  ],
  "next_cursor": "",
  "prev_cursor": ""
}
```
## Get the members of one of the returned collections

```
curl -X GET --header "Accept: application/json" "https://api.example.org/v1/collections/20.5000.999%2Fperseus.lattb/members"
```

```
{
  "contents": [
    {
      "id": "urn:cite:perseus:lattb.1.1",
      "location": "http://data.perseus.org/collections/cite/lattb/1.1.xml",
      "datatype": "20.5000.111/idfortreebankdatatype",
      "mappings": {
        "index": 1,
        "model": "20.5000.111/idforcitecollectionitemmodeltype"
    }
    {
      "id": "urn:cite:perseus:lattb.2.1",
      "location": "http://data.perseus.org/collections/cite/lattb/2.1.xml",
      "datatype": "20.5000.111/idfortreebankdatatype",
      "mappings": {
        "index": 2,
        "model": "20.5000.111/idforcitecollectionitemmodeltype"
      }
    },
    ....
    
  ],
  "next_cursor": "81fa6440-8ba2-4574-814f-e6fc5cec14be",
  "prev_cursor": ""
}
```

## Use a cursor to iterate a large result set

```
curl -X GET --header "Accept: application/json" "https://api.example.org/v1/collections/20.5000.999/perseus.lattb/members?cursor=81fa6440-8ba2-4574-814f-e6fc5cec14be"
```

```
{
  "contents": [
    {
      "id": "urn:cite:perseus:lattb.1001.1",
      "location": "http://data.perseus.org/collections/cite/lattb/1000.1.xml",
      "datatype": "20.5000.111/idfortreebankdatatype",
      "mappings": {
        "index": 1001,
        "model": "20.5000.111/idforcitecollectionitemmodeltype"
    }
    {
      "id": "urn:cite:perseus:lattb.1002.1",
      "location": "http://data.perseus.org/collections/cite/lattb/1002.1.xml",
      "datatype": "20.5000.111/idfortreebankdatatype",
      "mappings": {
        "index": 1002,
        "model": "20.5000.111/idforcitecollectionitemmodeltype"
      }
    },
    ....
    
  ],
  "next_cursor": "",
  "prev_cursor": "81fa6440-8ba2-4574-814f-e6fc5cec14be"
}
```

## Add a new collection

```
curl -X POST --header "Content-Type: application/json" --header "Accept: application/json" -d "{
  \"pid\": \"20.5000.999/perseus.aratb\",
  \"capabilities\": {
    \"isOrdered\": true,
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
    \"model\": \"20.5000.111/idfororderedcollectionmodeltype\",
    \"hasAccessRestrictions\": false,
    \"memberOf\": [
      {}
    ],
    \"siblings\": {
      \"next\": {},
      \"previous\": {}
    },
    \"descriptionOntology\": \"http://www.homermultitext.org/cite/rdf/\"
  },
 \"description\": {
        \"http://www.homermultitext.org/cite/rdf/orderedBy\": \"urn\",
        \"http://www.homermultitext.org/cite/rdf/description\": \"Collection of Arabic Treebank Data\"
      }
}" "https://api.example.org/v1/collections"
```

```
201 CREATED
```

## Add a new member data object to a collection

```
curl -X POST --header "Content-Type: application/json" --header "Accept: application/json" -d "{
  \"id\": \"urn:cite:perseus:lattb.5000.1\",
  \"location\": \"http://data.perseus.org/collections/cite/lattb/1002.1.xml\",
  \"datatype\": \"20.5000.111/idfortreebankdatatype\",
  \"mappings\": {
    \"model\": \"20.5000.111/idforcitecollectionitemmodeltype\"
  }
  
}" "https://api.example.org/v1/collections/20.5000.999/perseus.lattb/members"
```

```
201 CREATED
```

## Delete a member of a collection

```
curl -X DELETE --header "Accept: application/json" "https://api.example.org/v1/collections/20.5000.999%2Fperseus.lattb/members/urn%3Acite%3Aperseus%3Alattb.5000.1"
```

```
204 No Content
```

