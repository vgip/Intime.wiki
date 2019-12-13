# Vgip\Intime\Api\Result\ResultConnection

API Connection Result: storage to data from source (API), errors and other service data (request parameter and etc). Initialized automatically from Vgip\Intime\Api\Api. Returned by methods $api->getCountry(), $api->createDeclaration(), etc.


## getAnswerRaw()

Get raw answer from API as string. If the answer is empty, `null` will be returned.

```php
public function getAnswerRaw(): ?string;
```


## getAnswerArrayRaw()

Get the response with the raw data as an array. If the answer is empty, `null` will be returned.

```php
public function getAnswerArrayRaw(): ?array;
```

Result example:
```console
[0] => Array
        (
            [id] => 2290
            [parent_id] => 0
            [branch_type_id] => 2
            [branch_number] => 6
            [branch_name_ua] => Миколаїв - 6
            [branch_name_en] => Array
                (
                    [@nil] => true
                )

            [branch_name_ru] => Николаев - 6
            [branch_short_name_ua] => Миколаїв - 6
            [branch_short_name_en] => Array
                (
                    [@nil] => true
                )

            [branch_short_name_ru] => Николаев - 6
            [locality_id] => 151
            [latitude] => 46,982941
            [longitude] => 31,999182
            [company_id] => 1
            [address_ua] => пр. Героїв України, 3
            [address_en] => Array
                (
                    [@nil] => true
                )

            [address_ru] => пр. Героев Украины, 3
            [status] => 1
            [last_change] => 2018-12-03T13:57:59.000+02:00
        )
```

All keys and values of the answers from API data are unchanged.


## getAnswerArray()

Get answer as array with converted to internal format keys and values.

Result example:
```console
[1] => Array
        (
            [id] => 2290
            [parent_id] => 
            [type_id] => 2
            [number] => 6
            [name_ua] => Миколаїв - 6
            [name_en] => 
            [name_ru] => Николаев - 6
            [name_short_ua] => Миколаїв - 6
            [name_short_en] => 
            [name_short_ru] => Николаев - 6
            [locality_id] => 151
            [latitude] => 46,982941
            [longitude] => 31,999182
            [company_id] => 1
            [address_ua] => пр. Героїв України, 3
            [address_en] => 
            [address_ru] => пр. Героев Украины, 3
            [status] => 1
            [update_date] => 2018-12-03
        )
```

All keys and values of the answers from API data converted to internal format. If the answer is empty, `null` will be returned.

If necessary, you can use your own converter. To do this, create your own converter for the action (for example, as Vgip\Intime\Entity\Branch) and set it to Vgip\Intime\Api\Result\ProcessingSetter (Singleton) before starting the Vgip\Intime\Api\Api.

```php
getAnswerArray(): ?array
```


## getAnswerObject()

Get an array of objects using get*() methods to access object properties. If the answer is empty, `null` will be returned.

```console
[1] => Vgip\Intime\Entity\Helper\StorageHook Object
        (
            [data:Vgip\Intime\Entity\Helper\StorageHook:private] => Array
                (
                    [id] => 2290
                    [parentId] => 
                    [typeId] => 2
                    [number] => 6
                    [nameUa] => Миколаїв - 6
                    [nameEn] => 
                    [nameRu] => Николаев - 6
                    [nameShortUa] => Миколаїв - 6
                    [nameShortEn] => 
                    [nameShortRu] => Николаев - 6
                    [localityId] => 151
                    [latitude] => 46,982941
                    [longitude] => 31,999182
                    [companyId] => 1
                    [addressUa] => пр. Героїв України, 3
                    [addressEn] => 
                    [addressRu] => пр. Героев Украины, 3
                    [updateDate] => 2018-12-03
                    [status] => 1
                )
        )
```
Each key of the array written in the `data` private property is a reference point for a get function. For example, to get the `id` property you need to write such code: `...->getId()`, to get the `nameShortUa` property you need to write such code: `...->getNameShortUa()` and etc.

All keys (for use as a method) and values of the answers from API data converted to internal format.

```php
getAnswerObject(): ?array
```


## getError()

If errors occurred while connecting to the API, they will be written to Vgip\Intime\Error\Error object. If the correctness of the incoming data was validated, in case of errors found, information about them will also be recorded in this object.

Usage example:

```php
use Vgip\Intime\Api\Config AS IntimeApiConfig;
use Vgip\Intime\Api\Api AS IntimeApi;

$intimeApiConfig        = new IntimeApiConfig();
$intimeApi              = new IntimeApi($intimeApiConfig);
$resultConnection       = $intimeApi->getLocalityByRegionId(20);
$data                   = $resultConnection->getAnswerArray();
$error                  = $resultConnection->getError();
if (0 < $error->getErrorCounter()) {
    print_r($error->getErrorAll());
}
```

```php
getError(): Vgip\Intime\Error\Error;
```

## getAction()

Get action name, e.g. "district", "content_description", "declaration_create", etc, depending on the running method from Vgip\Intime\Api\Api (getDistrict(), getContentDescription(), createDeclaration() respectively). A complete list of titles is available here: Vgip\Intime\Dir\ActionAccordance.

```php
public function getAction(): string;
```


## getRequestUrl()

Get URL address of connection to API.

```php
getRequestUrl(): ?string;
```

## getRequestBody()

Get the request body if exists (for GET requests, the body is absent) or `null`. Data may contain key for API.

```php
getRequestBody(): ?string;
```

## getRequestData()

Get data for request building or `null`, if data not exists (request created without parameters e.g. `$api->getCountry()`).

```php
getRequestData(): ?array;
```


## getConnectionData()

Get all connection data as array. Data may contain key for API.

```php
getConnectionData(): array;
```