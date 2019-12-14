# Vgip\Intime\Api\Config

Main configuration option. All properties have public the same setter and getter methods. For example, the `$key` property is set using the `setKey()` method and can be get using `getKey()`.

All properties and their methods are in trait Vgip\Intime\Api\ConfigTrait.


## $key

The key is a user identifier used to authenticate and authorize the API user.

To use all the methods of the API, you can get key by registering on the site [intime.ua](https://intime.ua). To access only directories, such as a directory of countries, districts, branches and some others you can use the "free", not personalized key "10000000000001234567".


## $url

API URL to connect. Default values see in Vgip\Intime\Api\ConfigDefault, constants with name pattern "URL_*"

## $connectionType

Type of connection to API: REST or SOAP (SOAP not available yet, under construction).

## $connection


## $connectionTimeout


## $connectionSslVerifyPeer


## $connectionSslVerifyPeerName


## $restRequestType


## $restContentType


## $resultValidation


## $resultConnection


## $resultDataSkipIfError

