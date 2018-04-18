See [KeyValueService](https://github.com/simter/simter-kv/blob/master/simter-kv-data/src/main/kotlin/tech/simter/kv/service/KeyValueService.kt).

Provide APIs:

1. Retrieves a value by key : `fun getValue(key: String): Mono<String>`
2. Find all key-value pairs by key : `fun find(vararg keys: String): Mono<Map<String, String>>`
3. Create or update key-value pairs : `fun save(keyValues: Map<String, String>): Mono<Void>`
4. Delete key-value pairs by key : `fun delete(vararg keys: String): Mono<Void>`