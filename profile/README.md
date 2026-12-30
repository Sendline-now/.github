<a href="https://sendline.now">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://oss.sendline.now/brand/sendline/lockup-horizontal-full-dark-512.svg">
    <img src="https://oss.sendline.now/brand/sendline/lockup-horizontal-full-light-512.svg" alt="Sendline" width="256" height="80">
  </picture>
</a>

[sendline.now](https://sendline.now) is a catalog of action and extreme sports: gear, places, riders and results, by discipline.

We run it on Scala 3 and publish the libraries behind it:

| Library | What it does |
| --- | --- |
| [mongo4s](https://github.com/Sendline-now/mongo4s) | MongoDB client and repository layer |
| [logging4s](https://github.com/Sendline-now/logging4s) | Structured logging |
| [metrics4s](https://github.com/Sendline-now/metrics4s) | Typed Prometheus metrics |
| [oauth4s](https://github.com/Sendline-now/oauth4s) | OAuth 2.0 and OpenID Connect client |
| [clickhouse4s](https://github.com/Sendline-now/clickhouse4s) | ClickHouse client over the native protocol and HTTP |
| [surreal4s](https://github.com/Sendline-now/surreal4s) | SurrealDB client with compiler-checked graph queries |
| [opensearch4s](https://github.com/Sendline-now/opensearch4s) | OpenSearch client with typed queries and aggregations |
| [errand4s](https://github.com/Sendline-now/errand4s) | Durable jobs and a transactional outbox on MongoDB |
| [testkit4s](https://github.com/Sendline-now/testkit4s) | Real services for tests: MongoDB, ClickHouse, Valkey or any container, shared by every suite |
| [limits4s](https://github.com/Sendline-now/limits4s) | Rate limiting that holds across every copy of a backend, in Valkey, Redis or memory |
| [bridge4s](https://github.com/Sendline-now/bridge4s) | One interface for cats-effect, ZIO, Kyo, rapid and ox, for authors of libraries |

No core module depends on an effect system. cats-effect, ZIO, Kyo, rapid and ox are separate modules.

Docs are at **[oss.sendline.now](https://oss.sendline.now)**. The libraries are on [Maven Central](https://central.sonatype.com/namespace/now.sendline) under Apache 2.0.
