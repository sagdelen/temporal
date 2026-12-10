# MongoDB Persistence for Temporal

> **Production-grade MongoDB support for Temporal Server**

This fork adds MongoDB as a persistence backend for Temporal, providing an alternative to Cassandra, PostgreSQL, and MySQL.

---

## Overview

MongoDB persistence implements all required Temporal persistence interfaces:

| Store            | Status | Description                            |
| ---------------- | ------ | -------------------------------------- |
| Execution Store  | ✅     | Workflow state, history, mutable state |
| Task Store       | ✅     | Task queues, activity/workflow tasks   |
| Visibility Store | ✅     | Workflow listing, search attributes    |
| Shard Store      | ✅     | Shard ownership, range IDs             |
| Cluster Metadata | ✅     | Cluster configuration                  |
| Namespace Store  | ✅     | Namespace definitions                  |

---

## Quick Start

### Using Docker

```bash
# Pull the MongoDB-enabled Temporal image (always use a full, immutable tag)
docker pull agdelen/temporal:1.30.0-148.6-mongo.2-20260301T171107Z

# Start with Docker Compose (includes MongoDB)
docker compose -f docker/docker-compose-mongodb.yml up -d
```

### Configuration

```yaml
persistence:
  defaultStore: mongodb-default
  visibilityStore: mongodb-visibility
  datastores:
    mongodb-default:
      mongodb:
        hosts:
          - mongodb:27017
        database: temporal
        user: temporal
        password: temporal
    mongodb-visibility:
      mongodb:
        hosts:
          - mongodb:27017
        database: temporal_visibility
        user: temporal
        password: temporal
```

---

## Docker Images

### Image Tags

Every image is published under exactly one immutable tag that matches its git tag
(without the `v` prefix). An existing tag is never overwritten, and there are no
floating tags such as `1.30.0` or `1.30.0-mongo`.

| Tag                                                 | Description                                     |
| --------------------------------------------------- | ----------------------------------------------- |
| `agdelen/temporal:1.30.0-148.6-mongo.13`            | Build 13 on top of upstream `v1.30.0-148.6`     |
| `agdelen/temporal:1.30.0-148.6-mongo.13-{UTC time}` | Same, with an optional build timestamp          |
| `agdelen/temporal:1.30.0-148.6-mongo.13-fast`       | Fast build: **the test suite was skipped**      |

For production, pin the full tag or, preferably, the image digest
(`agdelen/temporal@sha256:...`). The digest of each build is shown in the workflow
run summary.

> The legacy floating tags `1.30.0`, `1.30.0-mongo`, `1.31.0` and `1.31.0-mongo` are
> no longer updated. Do not use them.

### Building Your Own Image

```bash
# Clone this repository
git clone https://github.com/sagdelen/temporal.git
cd temporal

# Build the image
make docker-build

# Or with custom tag
docker build -t my-temporal:mongodb .
```

---

## Versioning

This fork follows a versioning scheme that tracks upstream Temporal:

```
{upstream-tag}-mongo.{build}[-{timestamp}][-fast]

Example: 1.30.0-148.6-mongo.13
         │            │     │
         │            │     └── Build number (shared by all versions, always increases)
         │            └──────── Indicates MongoDB support
         └───────────────────── Upstream Temporal tag
```

Build numbers are allocated by the `Tag Release` workflow; see the
[upstream rebase guide](development/persistence/mongodb-upstream-rebase-guide.md#naming-conventions).

### Version Compatibility

| MongoDB Fork           | Upstream Temporal | MongoDB Server |
| ---------------------- | ----------------- | -------------- |
| `1.30.0-148.*-mongo.*` | 1.30.0            | 6.0+           |

---

## Testing & Validation

MongoDB persistence is validated through comprehensive testing:

### Server Tests (this repository)

```bash
# Unit tests
make unit-test

# Integration tests (requires MongoDB)
make integration-test

# Functional tests
make functional-test
```

### Load & E2E Tests

Extensive load testing is maintained in a separate repository:

**📦 [sagdelen/temporal-mongodb-tests](https://github.com/sagdelen/temporal-mongodb-tests)**

| Test Suite | Coverage                  |
| ---------- | ------------------------- |
| E2E Tests  | 329 functional tests      |
| Load Tests | Omes-based stress testing |

```bash
# Clone test repository
git clone https://github.com/sagdelen/temporal-mongodb-tests.git
cd temporal-mongodb-tests

# Run all tests
mise run setup
mise run tests      # 329 E2E tests
mise run load       # Load tests
```

See the [test repository README](https://github.com/sagdelen/temporal-mongodb-tests) for detailed instructions.

---

## Production Considerations

### Recommended MongoDB Configuration

```yaml
# Replica set is recommended for production
replicaSet: rs0

# Connection pool settings
maxPoolSize: 100
minPoolSize: 10

```

**Read preference and write concern are not set by Temporal.** `readPreference`
and `writeConcern` in the datastore config are ignored, and a warning is logged
if they are set:

- Reads always go to the primary. Temporal must read its own writes; reads from
  a lagging secondary could miss history or matching tasks.
- Writes and transactions use the write concern of the MongoDB deployment. Set
  it once on the cluster, for example
  `db.adminCommand({setDefaultRWConcern: 1, defaultWriteConcern: {w: "majority"}})`.
  `majority` is recommended on a replica set with three data-bearing members.
  On a replica set with an arbiter (PSA) MongoDB defaults to `w:1`, because
  `majority` there stops writes while a data-bearing member is down; choose
  between availability and durability deliberately.

### Resource Requirements

| Component       | Minimum | Recommended  |
| --------------- | ------- | ------------ |
| MongoDB Memory  | 4GB     | 16GB+        |
| MongoDB Storage | 20GB    | 100GB+ (SSD) |
| MongoDB CPU     | 2 cores | 4+ cores     |

### Monitoring

Key MongoDB metrics to monitor:

- `mongodb_connections_current` - Active connections
- `mongodb_opcounters_*` - Operation rates
- `mongodb_wiredtiger_cache_*` - Cache utilization
- `mongodb_repl_*` - Replication lag (if replica set)

---

## Limitations

Current limitations compared to upstream persistence backends:

| Feature             | Status             | Notes                      |
| ------------------- | ------------------ | -------------------------- |
| Archival            | ⏳ Not implemented | Planned for future release |
| Advanced Search     | ✅ Supported       | Via MongoDB aggregation    |
| Multi-cluster (XDC) | ⏳ Not tested      | May work, not validated    |

---

## Contributing

1. Fork [sagdelen/temporal](https://github.com/sagdelen/temporal)
2. Create a feature branch
3. Run tests: `make test`
4. Submit a pull request

---

## Support

- **Issues**: [GitHub Issues](https://github.com/sagdelen/temporal/issues)
- **Discussions**: [GitHub Discussions](https://github.com/sagdelen/temporal/discussions)

---

## License

Same as upstream Temporal - MIT License
