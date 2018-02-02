[home](Home)/[ElementMetadata](Element_metadata)

# Source metadata

The `Beotie\PSR7\DTOBridge\Metadata\Element\Source\SourceMetadata` is used to store the informations about where to find the data to extract into the `PSR7\Request`.

## Basic usage

Source metadata allow to specify source element name and location. For instance it allow to get a query string by it's variable name.

```php
$sourceMeta = new SourceMetadata();

$sourceMeta->setName('page');
$sourceName = $sourceMeta->getName();

$sourceMeta->setLocations([SourceMetadataInterface::LOCATION_ATTRIBUTE]);
$sourceMeta->addLocation(SourceMetadataInterface::LOCATION_QUERY);

$sourceMeta->removeLocation(SourceMetadataInterface::LOCATION_ATTRIBUTE);
$locations = $sourceMeta->getLocations();
```