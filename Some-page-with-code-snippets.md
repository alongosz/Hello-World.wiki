# Code Snippets

## PHP

```php
if ($object = $this->inMemory->get($key)) {
    $this->logger->logCacheHit($arguments ?: [$id], 3, true);

    return $object;
}
```

## JSON

```json
{
    "name": "ezsystems/ezplatform-kernel"
}
```

## Command line
```
docker-compose exec app pecl install -o -f xdebug
```