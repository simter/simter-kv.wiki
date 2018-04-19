See [KeyValueDao].

This interface should only be use by [KeyValueServiceImpl] inner. It is design to public just for multiple Dao implements.

It has two implementations this time:

- [JPA Implementation] on module [simter-kv-data-jpa]
- [Reactive MongoDB Implementation] on module [simter-kv-data-reactive-mongo]

Provide APIs:

1. Retrieves a value by key : `fun valueOf(key: String): Mono<String>`
2. Find all key-value pairs by key : `fun find(vararg keys: String): Mono<Map<String, String>>`
3. Create or update key-value pairs : `fun save(keyValues: Map<String, String>): Mono<Void>`
4. Delete key-value pairs by key : `fun delete(vararg keys: String): Mono<Void>`

[KeyValueDao]: https://github.com/simter/simter-kv/blob/master/simter-kv-data/src/main/kotlin/tech/simter/kv/dao/KeyValueDao.kt
[KeyValueService]: https://github.com/simter/simter-kv/blob/master/simter-kv-data/src/main/kotlin/tech/simter/kv/service/KeyValueService.kt
[KeyValueServiceImpl]: https://github.com/simter/simter-kv/blob/master/simter-kv-data/src/main/kotlin/tech/simter/kv/service/KeyValueServiceImpl.kt
[JPA Implementation]: https://github.com/simter/simter-kv/blob/master/simter-kv-data-jpa/src/main/kotlin/tech/simter/kv/dao/jpa/KeyValueDaoImpl.kt
[Reactive MongoDB Implementation]: https://github.com/simter/simter-kv/blob/master/simter-kv-data-reactive-mongo/src/main/kotlin/tech/simter/kv/dao/reactive/mongo/KeyValueDaoImpl.kt
[simter-kv-data-jpa]: https://github.com/simter/simter-kv/tree/master/simter-kv-data-jpa
[simter-kv-data-reactive-mongo]: https://github.com/simter/simter-kv/tree/master/simter-kv-data-reactive-mongo