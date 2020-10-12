##  Dependencies

In order to integrate the Boxalino narrative API in your Magento2 project, the following dependencies are active:
1. [Boxalino RTUX API PHP repository](https://github.com/boxalino/rtux-api-php)
2. [Boxalino RTUX Magento2 repository](https://github.com/boxalino/rtux-shopware)
3. Shpware 6.3.x 

## Integration strategy

The integration plugin can be developed using the provided guidelines in the [integration repository](https://github.com/boxalino/rtux-integration-shopware/wiki).
The integration team has full control over the development, testing & deployment of the integration plugin. 
Each of the guidelines/use-cases described in the Wiki have links to point to the code. Each of the Framework model/class is providing additional comments which can help extend/rewrite the basse.

### The [REQUEST component](https://github.com/boxalino/rtux-api-php/tree/master/src/Service/Api/Request)

The main elements of a request are:
1. The [_Request Definition Interface_](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/RequestDefinition.php) is the data contract for the *request*: it describes the properties required for the API JSON request. Based on the context of the scenario used, the options are: autocomplete, item listing and search request definition.

2. The [_Request Context Interface_](https://github.com/boxalino/rtux-api-php/tree/master/src/Service/Api/Request/Context) is using the matching _Request Definition Interface_ . This layer receives the framework *Request* entity, transforms it to a JSON request (by using the  [RequestTransformerInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/RequestTransformerInterface.php) and the matching RequestDefintionInterface)

3. An [_API page loader_](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiPageLoader.php) is using the provided _request context interface_ in order to make the API call. The output is the [_API response page_](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Page/ApiResponsePage.php) which is then used in the block to access the content.

### The [RESPONSE component](https://github.com/boxalino/rtux-api-php/tree/master/src/Service/Api/Response)

It is possible to have access to a JSON response, but it is also possible to use *accessor* definitions in order to create objects from the JSON, maintaining the properties.

1. The [*Accessor*](https://github.com/boxalino/rtux-api-php/tree/master/src/Service/Api/Response/Accessor) is configured in the DI by [matching a Boxalino accessor (as configured in the layout block) to a definition](https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/config/services/api/accessor.xml), starting with the level of the "block". 

2. The accessor should not be confused with the *model* property configured on the Layout Block. The model is used to specify the object in which the collection is accessed (ex: [entity model for the bx-hits list](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Listing/ApiEntityCollectionModel.php), [facet model](https://github.com/boxalino/rtux-shopware/blob/master/src/Framework/Content/Listing/ApiFacetModel.php) for the bx-facets list, etc)
