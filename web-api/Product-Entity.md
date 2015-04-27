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

#### Uploading product images
Multiple images can be uploaded for a product by a single multipart form data POST request. Binary file data and additional (product) data are multipart MIME formatted.
```
POST http://localhost:1260/api/v1/Uploads/ProductImages
Content-Type: multipart/form-data; boundary=----------2a7fbadf8e7d4276b4a5fdbb9f877e11
 
------------2a7fbadf8e7d4276b4a5fdbb9f877e11
Content-Disposition: form-data; name="Id"
 
1
------------2a7fbadf8e7d4276b4a5fdbb9f877e11
Content-Disposition: form-data; name="my-image1"; filename="iphone-white.png"
Content-Type: image/png
 
<Binary image data here (length 74290 bytes)...>
------------2a7fbadf8e7d4276b4a5fdbb9f877e11
Content-Disposition: form-data; name="my-image2"; filename="iphone-black.jpg"
Content-Type: image/jpeg
 
<Binary image data here (length 269008 bytes)...>
------------2a7fbadf8e7d4276b4a5fdbb9f877e11--
```
First you have to specify a product identifier to identify the product entity the images should be associated with. There are three types of identifiers:

- **Id**: The SmartStore.NET internal, numeric product record identifier.
- **Sku**: The stock keeping unit of the product.
- **Gtin**: A global trade item number like UPC (in North America), EAN (in Europe), JAN (in Japan) and ISBN (for books).

Use one of these types and a proper value to identify the product. In the example Id is used with a value of 1.
You do not have to care about if one of the uploaded images already exists. The Web API automatically ensures that a product has no equal images when processing your upload.

The response is always a JSON formatted composite model with following properties:
- **Name**: The name attribute of the content-disposition multipart header.
- **Filename**: The filename attribute of the content-disposition multipart header.
- **MediaType**: The media (mime) type of the content-type multipart header.
- **Exists**: Indicates whether the uploaded image already exist and therefore has been skipped.
- **Inserted**: Indicates whether the uploaded image has been inserted.
- **ImageUrl**: The Url of the default size image.
- **ThumbImageUrl**: The Url of the thumbnail image.
- **FullSizeImageUrl**: The Url of the full size image.
- **ContentDisposition**: Raw custom parameters of the content-disposition multipart header.
- **Picture**: The picture entity. Can be null.

Image uploading could be a resource intensive process. It is recommended to use the async and await syntax (.NET framework 4.5), a continuation task (.NET framework 4.0) or any other parallel asynchronous mechanism targeting payload efficiency.