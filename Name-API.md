Name API supports:
- Person's gender detection ([aiNameGenderize](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AiNameGenderize))
- Format name ([aiNameFormat](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AiNameFormat))
- Compare names ([aiNameMatch](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AiNameMatch))
- Expand name into list of possible alternatives ([aiNameExpand](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AiNameExpand))
- Complete name ([aiNameComplete](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AiNameComplete))
- Parse out a person's name from an email address ([aiNameParseEmailAddress](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AiNameParseEmailAddress))
- Parse name to components ([aiNameParse](https://github.com/aspose-email-cloud/aspose-email-cloud-php/blob/master/doc/EmailApi.md#AiNameParse))

See examples below:
- Detect a person's gender by name
```php
$result = $api->aiNameGenderize(new AiNameGenderizeRequest("John Cane"));
// the result contains a list of hypothesis about a person's gender.
// all hypothesis include score, so you can use the most scored version,
// which will be the first in a list:
echo $result->getValue()[0]->getGender(); //prints "Male"
```
- Format person's name using defined format
```php
$result = $api->aiNameFormat(new AiNameFormatRequest(
    "Mr. John Michael Cane", null, null, null, null, "%t%L%f%m"));
echo $result->getName(); //prints "Mr. Cane J. M."
```
- Compare the names to find out if they belong to the same person or not
```php
$first = "John Michael Cane";
$second = "Cane J.";
$result = $api->aiNameMatch(new AiNameMatchRequest($first, $second));
echo $result->getSimilarity() >= 0.5 ? "true" : "false"; //prints "true", names look similar
```
- Expand a person's name into a list of possible alternatives
```php
$name = "Smith Bobby";
$result = $api->aiNameExpand(new AiNameExpandRequest($name));
$expandedNames = array_map(function($weightedName) {
    return $weightedName->getName();
}, $result->getNames());
foreach($expandedNames as $name)
{
    echo $name; //prints "Mr. Smith", "B. Smith", etc.
}
```
- Get k most probable names for given starting characters

```php
$prefix = "Dav";
$result = $api->aiNameComplete(new AiNameCompleteRequest($prefix));
$names = array_map(function ($weightedName) use ($prefix) {
    return $prefix.$weightedName->getName();
}, $result->getNames());
foreach($names as $name)
{
    echo $name; //prints "David", "Dave", "Davis", etc.
}
```
- Parse out a person's name from an email address

```php
$address = "john-cane@gmail.com";
$result = $api->aiNameParseEmailAddress(
    new AiNameParseEmailAddressRequest($address));
$extractedNames = array_map(function ($value) {
    return $value->getName();
}, $result->getValue());
$reduced = array_reduce($extractedNames, 'array_merge', array());
$givenName = array_values(array_filter($reduced, function ($value) {
    return $value->getCategory() == "GivenName";
}))[0];
$surname = array_values(array_filter($reduced, function ($value) {
    return $value->getCategory() == "Surname";
}))[0];
echo $givenName; //John
echo $surname; //Cane
```