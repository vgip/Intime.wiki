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

Get answer as array with converted keys and values. 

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

All keys and values of the answers from API data converted to internal format.


```php
getAnswerArray(): ?array
```




