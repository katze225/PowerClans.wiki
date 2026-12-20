# Building

Requires Maven and JDK 17+ (the build uses `--release 8`, so the bytecode runs on Java 8+).

```bash
mvn clean package
```

The jar is written to `target/PowerClans-1.7.0.jar`.

Bundled into the jar (shaded):
- PacketEvents
- bStats
- item-nbt-api
- Gson
- SQLite JDBC and MySQL Connector/J
- Adventure 4.26.1 (for PacketEvents compatibility with newer servers)

Provided by the server: Paper API, Vault, PlaceholderAPI, ACF.
