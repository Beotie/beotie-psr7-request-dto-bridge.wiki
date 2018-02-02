[home](Home)/[ElementMetadata](Element_metadata)

# Option metadata

The `Beotie\PSR7\DTOBridge\Metadata\Element\Options\OptionMetadata` is used to store the informations about data restriction or enlargement. For example it define a default value for an unexisting value.

## Basic usage

### Required state

The required state indicate if the request parser must decline process on unexisting value. An element cannot be required and hae default value.

```php
$optionMeta = new OptionMetadata();

$optionMeta->setRequired(true);
$required = $optionMeta->isRequired();
```

> Note required is false by default

### Default value

The default value indicate if an unexisting element should be override by default one.

```php
$optionMeta = new OptionMetadata();

$issetDefault = $optionMeta->hasDefault();
$default = $optionMeta->getDefault();

$optionMeta->removeDefault()->setDefault(null);
```

> Note there is no default value by default

### Allowed types

Allow to define the allowed type of the value.

```php
$optionMeta = new OptionMetadata();

$issetTypes = $optionMeta->hasAllowedTypes();
$types = $optionMeta->getAllowedTypes();

$optionMeta->setAllowedTypes(['string', 'bool']);
$optionMeta->removeAllowedType('string')->addAllowedType('int');
```

> Note there is no allowed type by default, so all are allowed

### Allowed values

Allow to define the allowed values of the element.

```php
$optionMeta = new OptionMetadata();

$issetValues = $optionMeta->hasAllowedValues();
$values = $optionMeta->getAllowedValues();

$optionMeta->setAllowedValues([1, 0, false, 'hello']);
$optionMeta->removeAllowedValue('hello')->addAllowedValue(true);
```

> Note there is no allowed value by default, so all are allowed
