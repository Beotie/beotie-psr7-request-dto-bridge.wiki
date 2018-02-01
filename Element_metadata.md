[Go to home](Home)

# Element metadata

The `Beotie\PSR7\DTOBridge\Metadata\Element\ElementMetadata` is used to store the informations about how to map a specific request element to a DTO.
It store an instance of [`Beotie\PSR7\DTOBridge\Metadata\Element\Source\SourceMetadata`](Source_metadata), an instance of [`Beotie\PSR7\DTOBridge\Metadata\Element\Options\OptionMetadata`](Option_metadata), a destination, as string, and instance of `Beotie\PSR7\DTOBridge\Parser\ParserInterface` as pre-parser and post-parser.

## Basic usage

As container for the mapping information, it usage is simple :

### Source management

```php
$meta = new ElementMetadata();
$meta->setSourceMeta(new SourceMetadata());
$sourceMeta = $meta->getSourceMeta();
```

### Option management

```php
$meta = new ElementMetadata();
$meta->setOptionMeta(new OptionMetadata());
$sourceMeta = $meta->getOptionMeta();
```

### Destination management

```php
$meta = new ElementMetadata();
$meta->setDestination('dtoProperty');
$destination = $meta->getDestination();
```

### Parser management

```php
$meta = new ElementMetadata();
$meta->setPreParser(new MyPreParser());
$meta->setPostParser(new MyPostParser());

$preParser = $meta->getPreParser();
$postParser = $meta->getPostParser();
```

## Create your own

The `Beotie\PSR7\DTOBridge\Metadata\Element\ElementMetadata` implement the `Beotie\PSR7\DTOBridge\Metadata\Element\ElementMetadataInterface` and make use of `ElementDestinationTrait`, `ElementOptionTrait`, `ElementParserTrait`, `ElementSourceTrait` form `Beotie\PSR7\DTOBridge\Metadata\Element\ElementTraits` namespace. So to make your own `ElementMetadata`, simply implement the `ElementMetadataInterface` interface, use unchanged feature trait and write your own methods.
