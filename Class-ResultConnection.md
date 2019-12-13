# Vgip\Intime\Api\Result\ResultConnection

API Connection Result: storage to data from source (API), errors and other service data (request parameter and etc). Initialized automatically from Vgip\Intime\Api\Api. Returned by methods $api->getCountry(), $api->createDeclaration(), etc.

## getAction()

Get action name, e.g. "district", "content_description", "declaration_create", etc, depending on the running method from Vgip\Intime\Api\Api (getDistrict(), getContentDescription(), createDeclaration() respectively). A complete list of titles is available here: Vgip\Intime\Dir\ActionAccordance.

```php
public function getAction(): string;
```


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






