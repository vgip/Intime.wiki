# Vgip\Intime\Api\Api

A wrapper for server methods such as COUNTRY_BY_ID, AREA_BY_ID and other.
Actual accordance see in private property $actionAccordance method in Vgip\Intime\Dir\ActionAccordance

See the class Vgip\Intime\Api\Api comments for descriptions of method parameters.


## Accordance of Api Class methods to server actions

Actual accordance see in private property $actionAccordance method in Vgip\Intime\Dir\ActionAccordance

Api methods | Server action
------------ | -------------
getCountry(int $id = null) | COUNTRY_BY_ID
getRegion(int $id = null, int $countryId = null, string $name = null), getArea(int $id = null, int $countryId = null, string $name = null)  | AREA_FILTERED
getDistrict(int $id = null, int $countryId = null, int $regionId = null, string $name = null), getDistrictById(int $id = null) | DISTRICT_FILTERED
getLocality(int $id = null, int $countryId = null, int $regionId = null, int $districtId = null, string $name = null), getLocalityByRegionId(int $regionId = null) | LOCALITY_FILTERED

Other methods see in class - documentation under construction.