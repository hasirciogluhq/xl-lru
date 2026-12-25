# xl-lru

An in-memory cache with a size and a time limit for [xlang](https://github.com/hasirciogluhq/xlang).

[![ci](https://github.com/hasirciogluhq/xl-lru/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-lru/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-lru
xl pkg install
```

## Usage

```xlang
from "std" import println, String
from "github.com/hasirciogluhq/xl-lru" import LruCache

@entry fn main() -> i32 {
    local ages = LruCache<String, i32>(2)       // at most 2 entries
    ages.put(String("ada"), 36)
    ages.put(String("alan"), 41)

    local ada = String("ada")
    println("{}", *ages.get(&ada).unwrap())     // 36, and ada is now the newest

    ages.put(String("grace"), 85)               // drops alan, the least recently used
    for entry in ages.iter() { println("{}: {}", entry.0, *entry.1) }
    return 0
}
```

A second argument limits the time as well:

```xlang
local sessions = LruCache<String, Session>(10000, 60000)    // each entry stays for a minute
sessions.putFor(id, session, 5000)                          // this one for 5 seconds
```

The time counts from `put`; reading an entry does not extend it.

| Method | |
|---|---|
| `put(key, value)` | stores the value as the newest entry; drops the oldest when the cache is full |
| `putFor(key, value, ttlMs)` | the same with a time limit of its own, `0` for none |
| `get(&key)` | `Option<*V>`; the entry becomes the newest |
| `peek(&key)`, `contains(&key)` | look without changing the order or the statistics |
| `remove(&key)` | takes the value out, as `Option<V>` |
| `popOldest()` | takes the least recently used entry out, as `Option<(K, V)>` |
| `prune()` | drops every entry whose time is over and returns how many |
| `resize(capacity)` | changes how many entries fit |
| `iter()` | `(*K, *V)` pairs, the newest first |
| `length()`, `isEmpty()`, `clear()` | |

Every operation on one key takes constant time. `prune`, `popOldest` and `iter` walk the entries.

- **Keys** implement `HashKey` of the stdlib, as `String` does. The cache owns its keys and values.
- **Pointers** from `get`, `peek` and `iter` are good until that entry is replaced or dropped.
- **Expired entries** are dropped when they are met. Until then they take up room and count in `length()`; `prune()` clears them.
- **Statistics** are in `stats`: `hits`, `misses`, `evictions`, `expirations`.
- **Threads**: the cache has no lock. Guard it with a `Mutex` when several threads use it.
- **Tests** can set `now`, a `fn() -> i64` in milliseconds, to a clock of their own.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the example above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
