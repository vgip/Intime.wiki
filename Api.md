# Vgip\Intime\Api\Api

A wrapper for server methods such as COUNTRY_BY_ID, AREA_BY_ID and other.

See the class Vgip\Intime\Api\Api comments for descriptions of method parameters.


## Accordance of Api Class methods to server actions

Actual accordance see in private property `$actionAccordance` method in `Vgip\Intime\Dir\ActionAccordance`

Api methods | Server action
------------ | -------------
getCountry() | COUNTRY_BY_ID
getRegion(), getArea()  | AREA_FILTERED
getDistrict(), getDistrictById() | DISTRICT_FILTERED
getLocality(), getLocalityByRegionId() | LOCALITY_FILTERED
getBranch() | BRANCH_FILTERED

### Country
```php
getCountry(int $id = null): ResultConnectionInterface;
```

### Region (Area)
```php
getRegion(int $id = null, ?int $countryId = 215, string $name = null): ResultConnectionInterface;
getArea(int $id = null, ?int $countryId = 215, string $name = null): ResultConnectionInterface;
```
Default country id #215 is Ukraine. If set to `null`, then the server will still return results only for Ukraine.

Property $name does not affect the output of results, any value is interpreted by the server as null.

### District
```php
getDistrict(int $id = null, int $countryId = null, int $regionId = null, string $name = null): ResultConnectionInterface;
getDistrictById(int $id = null): ResultConnectionInterface;
```

### Locality
```php
getLocality(int $id = null, int $countryId = null, int $regionId = null, int $districtId = null, string $name = null): ResultConnectionInterface;
getLocalityByRegionId(int $regionId = null): ResultConnectionInterface;
```

### Branch
```php
getBranch(int $id = null, int $countryId = null, int $regionId = null, int $districtId = null, int $localityId = null, string $name = null): ResultConnectionInterface
```

Other methods see in class - documentation under construction.