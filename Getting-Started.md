## The bitcodin API 

The bitocdin REST API enables you to interact directly with the bitcodin cloud-transcoding platform from anywhere where you can send an HTTP request. This comes along with the possibility to integrate bitcodin directly into your application, web portal, media workflows, etc. and fully automate your transcoding process. 

bitcodin also provides a wide range of API clients for the most common programming languages and platforms. These clients are a wrapper on top of our REST API to ease development and help out customers to integrate bitcodin with lowest efforts. 

## Request Format

GET requests have their parameter in the URL. For POST and PUT requests, the request body must be JSON, with the Content-Type header set to `application/json`.

Authentication is done via HTTP headers. The `bitcodin-api-key` header authenticates the endpoint, you just have to use your bitcodin API key. You can find your API key in the bitcodin portal at http://portal.bitcodin.com in your account settings as shown in the figure: 

![bitcodin settings dialog with API key](https://camo.githubusercontent.com/161e1276ef34c0d770fbabbbb99f4126ab0c1da0/687474703a2f2f7777772e626974636f64696e2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031352f30362f6170695f6b65792e706e67)

Secure communication using HTTPs is possible. API requests can also select a specific API version using the `bitcodin-api-version` header. here you can see a header example

```HTTP
Content-Type: application/json
bitcodin-api-version: v1
bitcodin-api-key: yoursuperfancyencryptedapikey
``` 

For Javascript usage, bitcodin supports cross-origin resource sharing (CORS), so that users can use these headers in conjunction with XMLHttpRequest.

## Response Header

The response format for all requests is a JSON object.

Whether a request succeeded is indicated by the HTTP status code. A 2xx status code indicates success, whereas a 4xx status code indicates failure. When a request fails, the response body is still JSON, but always contains information which you can use for debugging. 

## Basic API Example

In the following you can see an sample request to add an new input file to bitcodin. This is a POST request, containing the JSON with the input configuration: 

Header
```HTTP
Content-Type: application/json
bitcodin-api-version: v1
bitcodin-api-key: yoursuperfancyencryptedapikey
```
Body
```HTTP
{ 
    "type": "url",
    "url": "http://www.example.com/yourfolder/yourmovie.mp4"
}
```

Once this request is send, bitcodin will add this input 