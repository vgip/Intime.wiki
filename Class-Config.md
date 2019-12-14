# Vgip\Intime\Api\Config

Main configuration option. All properties have public the same setter and getter methods. For example, the `$key` property is set using the `setKey()` method and can be get using `getKey()`.

All properties and their methods are in trait Vgip\Intime\Api\ConfigTrait.

You can view the default values and their possible options in the class Vgip\Intime\Api\ConfigDefault constants.


## $key

_Property type:_ **string**

The key is a user identifier used to authenticate and authorize the API user.

To use all the methods of the API, you can get key by registering on the site [intime.ua](https://intime.ua). To access only directories, such as a directory of countries, districts, branches and some others you can use the "free", not personalized key "10000000000001234567".


## $url

_Property type:_ **string**

API URL to connect. Default values see in Vgip\Intime\Api\ConfigDefault, constants with name pattern "URL_*"


## $connectionType

_Property type:_ **string**

Type of connection to API.

Available values: REST or SOAP (SOAP not available yet, under construction).


## $connection

_Property type:_ **string**

Class name in namespace.


## $connectionTimeout

_Property type:_ **int**

Timeout to connect to a remote Intime API server in second.


## $connectionSslVerifyPeer

_Property type:_ **bool**

Require (`true`) or not (`false`) verification of SSL certificate used if SSL (https) connection used.


## $connectionSslVerifyPeerName

_Property type:_ **bool**

Require (`true`) or not (`false`) verification of peer name if SSL (https) connection used.


## $restRequestType

_Property type:_ **string**

REST request type. 

Available values: "GET" or "POST".

It is recommended to use only POST because GET values ​​are not available for all actions (it is written in the server documentation for API). In reality, GET requests work only for several actions.

## $restContentType

_Property type:_ **string**

REST content type header.

Available values: "application/json", "application/xml" and "text/xml".

The header affects the type of response received (XML or JSON).


## $resultValidation

_Property type:_ **bool**

Validate data (`true`) or not (`false`) from API result.

Only applicable if running Vgip\Intime\Api\Api methods `getAnswerArray()` or `getAnswer()`.


## $resultConnection

_Property type:_ **Vgip\Intime\Api\ResultConnectionInterface Object**

Object with connection results.


## $resultDataSkipIfError

_Property type:_ **bool**

Hide API response row results if at least one error is found in it.

Only applicable if running Vgip\Intime\Api\Api methods `getAnswerArray()` or `getAnswer()` and $this->resultValidation() set to `true`.


