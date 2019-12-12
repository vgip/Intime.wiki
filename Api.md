# Vgip\Intime\Api\Api

A wrapper for server methods such as COUNTRY_BY_ID, AREA_BY_ID and other.

See the class Vgip\Intime\Api\Api comments for descriptions of method parameters.

## Parameter Processing

Despite the declared parameter `$name`, which is used in many API methods, in fact it is not used and does not affect the return of results. The parameter was left in the hope that Intime developers will someday make the API functionality match the documentation.

By default (if not set) for all methods where the `$countyId` parameter is used, it is 215 (Ukraine). This functionality is not declared in Intime API documentation, experimentally identified.

## Accordance of Api Class methods to server actions

Actual accordance see in private property `$actionAccordance` method in `Vgip\Intime\Dir\ActionAccordance`

Vgip\Intime\Api\Api methods | Intime API action
------------ | -------------
getCountry() | COUNTRY_BY_ID
getRegion(), getArea()  | AREA_FILTERED
getDistrict(), getDistrictById(), getDistrictByRegionId(),  getDistrictByAreaId()| DISTRICT_FILTERED
getLocality(), getLocalityById(), getLocalityByRegionId(), getLocalityByAreaId(), getLocalityByDistrictId() | LOCALITY_FILTERED
getBranch(), getBranchById(), getBranchByRegionId(), getBranchByAreaId(), getBranchByDistrictId(), getBranchByLocalityId() | BRANCH_FILTERED
getBranchApi2() | BRANCH_BY_DC
getBranchWorkHours() | BRANCH_WORK_HOURS
getContentDescription() | GOODS_DESC_BY_ID
getPackaging() | BOX_BY_ID
createDeclaration() | DECLARATION_INSERT_UPDATE
updateDeclaration() | DECLARATION_UPDATE
deleteDeclaration() | DECLARATION_DELETE
getDeclaration() | INFO_TN
getDeclarationCalculate() | DECLARATION_CALCULATE
getDeclarationStatus() | DECLARATION_STATUS_HISTORY 
getDeclarationStatusByAdditionalNumber() | DECLARATION_STATUS_HIST


### Country
```php
getCountry(int $id = null): ResultConnectionInterface;
```

### Region (Area)
```php
getRegion(int $id = null, ?int $countryId = 215, string $name = null): ResultConnectionInterface;
getArea(int $id = null, ?int $countryId = 215, string $name = null): ResultConnectionInterface;
```

### District
```php
getDistrict(int $id = null, int $countryId = null, int $regionId = null, string $name = null): ResultConnectionInterface;
getDistrictById(int $id = null): ResultConnectionInterface;
getDistrictByRegionId(int $regionId = null): ResultConnectionInterface;
getDistrictByAreaId(int $regionId = null): ResultConnectionInterface;
```

### Locality
```php
getLocality(int $id = null, int $countryId = null, int $regionId = null, int $districtId = null, string $name = null): ResultConnectionInterface;
getLocalityById(int $id = null): ResultConnectionInterface;
getLocalityByRegionId(int $regionId = null): ResultConnectionInterface;
getLocalityByAreaId(int $regionId = null): ResultConnectionInterface;
getLocalityByDistrictId(int $districtId = null): ResultConnectionInterface;
```

### Branch
```php
getBranch(int $id = null, int $countryId = 215, int $regionId = null, int $districtId = null, int $localityId = null, string $name = null): ResultConnectionInterface;
getBranchById(int $id = null): ResultConnectionInterface;
getBranchByRegionId(int $regionId = null): ResultConnectionInterface;
getBranchByAreaId(int $regionId = null): ResultConnectionInterface;
getBranchByDistrictId(int $districtId = null): ResultConnectionInterface;
getBranchByLocalityId(int $localityId = null): ResultConnectionInterface;
```


### Branch (Old id from API v2.0)

The method is intended for retrieving information on branches by the API 2.0 identifiers.

```php
getBranchApi2(int $idApi2 = null): ResultConnectionInterface;
```


### Branch Hours

```php
getBranchWorkHours(int $branchId = null): ResultConnectionInterface;
```


### Content Description
 
```php
getContentDescription(int $id = null): ResultConnectionInterface;
```


### Packaging

```php
getPackaging(int $id = null): ResultConnectionInterface;
```


### Declaration Create

```php
createDeclaration(array $data): ResultConnectionInterface;
```


### Declaration Update

```php
updateDeclaration(array $data): ResultConnectionInterface;
```


### Declaration Delete

```php
deleteDeclaration(string $id = null): ResultConnectionInterface;
```


### Declaration

```php
getDeclaration(string $id = null): ResultConnectionInterface;
```


### Declaration Calculate

```php
getDeclarationCalculate(array $data): ResultConnectionInterface;
```


### Declaration Status

```php
getDeclarationStatus(string $id = null, string $additionalId = null): ResultConnectionInterface;
```


### Declaration Status by Additional Number

```php
getDeclarationStatusByAdditionalNumber(string $id = null, string $additionalNumber = null): ResultConnectionInterface
```

