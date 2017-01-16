# Despatch Bay SOAP API v14 #

To access and manage your Despatch Bay (www.despatchbay.com) account using the Despatch Bay API, you build a client application that connects to one or more of the provided web services. While each service can be used independently, most real-world scenarios require that a client application uses multiple services.

The core messaging technology for the Despatch Bay API is [SOAP](https://en.wikipedia.org/wiki/SOAP), which is an XML and HTTP-based protocol supported by most programming languages and frameworks. 

## Authentication
The web services are secured by means of [HTTP Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). 

Within the Despatch Bay API settings control panel ([despatchbay.com/account/api-integration](https://despatchbay.com/account/api-integration)) it is possible to generate one or more sets of API credentials. A single set of API credentials consists of two tokens, an `apiuser` and an `apikey`. These tokens must be used as the values of `login` and `password` respectively when authenticating against the API. 

Example using the native PHP SoapClient

```php
$apiuser = 'YOUR_API_USER';
$apikey = 'YOUR_API_KEY';
$soapUrl = "https://api.despatchbay.com/soap/v14/shipping?wsdl";
$soapOptions = array ('login' => $apiuser,'password' => $apikey);
$client = new SoapClient($soapUrl, $soapOptions);
```

For more details on how to use HTTP Basic Authentication you should consult the documentation for your chosen SOAP client.

## DateTime Format and Time Zone

Despatch Bay uses the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) combined format for dateTime stamps being submitted to and returned from the API. Please be sure to submit all dateTime values as `yyyy-mm-dd hh:mm:ss` (24 hour notation). Example - `2016-11-29 23:59:59`

The time zone represented in all API responses is `Europe/London`. We ask that you make any time zone conversions before submitting DateTime data to the Despatch Bay API.

## Services

* [Account Service](Account-Service)
* [Addressing Service](Addressing-Service)
* [Shipping Service](Shipping-Service)
* [Tracking Service](Tracking-Service)