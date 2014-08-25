## Working with the product entity

#### Getting a product with name _SmartStore eBay SmartSeller_

```
    GET http://localhost:1260/odata/v1/Products?$top=1&$filter=Name eq 'SmartStore eBay SmartSeller'
```

#### Get child products of group product with ID 210

```
    GET http://localhost:1260/odata/v1/Products?$top=120&$filter=ParentGroupedProductId eq 210
```

#### Get final price of product with ID 211

```
    POST http://localhost:1260/odata/v1/Products(211)/FinalPrice
```

Note the post method. There is a second action _LowestPrice_ which serves the lowest possible price for a product.

#### Managing product attributes

You can use the following endpoints: _ProductAttributes_ (types of attributes), _ProductVariantAttributes_ (attribute types mapped to a product), _ProductVariantAttributeValues_ (attribute values assigned to product) and optionally _ProductVariantAttributeCombinations_ (additional information for particular attribute combinations). Because managing attributes that way can lead to some extra work, there is an action method _ManageAttributes_ that wraps up the most important steps.

```
    POST http://localhost:1260/odata/v1/Products(211)/ManageAttributes
	{"Synchronize":true,"Attributes":[
		{"Name":"Color","IsRequired":false,"Values":[
			{"Name":"Red"},{"Name":"Green","IsPreSelected":true},{"Name":"Blue"}
		]},
		{"Name":"Size","Values":[
			{"Name":"Large"},{"Name":"X-Large","IsPreSelected":true}
		]}
	]}
```

That request configurates a product with the ID 211 with two attributes _Color_ and _Size_ and its values _Red, Green, Blue_ and _Large, X-Large_. The action parameter _Attributes_ is of type _ManageAttributeType_. See the OData metadata document for a complete list of available properties. If _Synchronize_ is set to _false_ only missing attributes and attribute values are inserted. If set to _true_ existing records are also updated and values that are not included in the request body are removed from the database. If you pass an empty value array the attribute and all its values are removed from the product.

The following method creates all possible attribute combinations for a product with the ID 211

```
	POST http://localhost:1260/odata/v1/Products(211)/CreateAttributeCombinations
```

As a first step this action always deletes all existing attribute combinations (for a product).