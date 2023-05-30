

Smart datasets allow the user to expose a computed dataset an existing source dataset. A smart dataset is configured with a transform and dataset. When the dataset is accessed the transform is applied to the changes in the datasets to create new entities that are served to the client. 

The basic config for this dataset is:

```
{
  "type": "smart_dataset",  
  "name": "publish.enrichedpeople",
  "description": "Enriched People Dataset",
  "dataset": "core.people",
  "transform" : "base64==",  
}
```
 
The transform is encoded in base64 and is a javascript script that can make use of all the query context functions to interact with data in the datahub. 

The script must implemented the following signature such that it can be called by the smart dataset Go machinery.

```
function apply_transform(entities) {
   // code in here

   // return array of entities
   return entities
}
```

As well as the basic ability to reshape entities on the way out of the datahub we also consider some other functions that are exposed as first class constructs.

- schema validation
- schema shaping
- declarative mappings and filters

Some of how these could look are sketched below

```
{
  "schema" : "http://data.mimiro.io/cima/v1.0.0/egcl.json",
  "validation_type" : "strict | open",
  "validation_mode" : "error | inline" 

  "mappings" : [
    {
      "property" : "http://data.mimiro.io/cima/default",
      "target_property" : "http://data.mimiro.io/cima/defaultvalue",
    }
  ],
  "filters" : [
    {
      "property" : "http://data.mimiro.io/cima/name",
      "operator" : "eq",
      "value" : "daisy"
      "include" : true
    }
  ]
}
```
