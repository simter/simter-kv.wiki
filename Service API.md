See [KeyValueService].

This interface is design for all external modules to use. It has a default implementation [KeyValueServiceImpl]

Provide APIs:

1. Retrieves a value by key : `fun valueOf(key: String): Mono<String>`
2. Find all key-value pairs by key : `fun find(vararg keys: String): Mono<Map<String, String>>`
3. Create or update key-value pairs : `fun save(keyValues: Map<String, String>): Mono<Void>`
4. Delete key-value pairs by key : `fun delete(vararg keys: String): Mono<Void>`


[KeyValueService]: https://github.com/simter/simter-kv/blob/master/simter-kv-data/src/main/kotlin/tech/simter/kv/service/KeyValueService.kt
[KeyValueServiceImpl]: https://github.com/simter/simter-kv/blob/master/simter-kv-data/src/main/kotlin/tech/simter/kv/service/KeyValueServiceImpl.kt