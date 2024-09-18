## Goals
* Automatic memory mangement (expiration)
* Does not block authz decisions
* Searchable / Filterable

## Possible Database backends

* **Darkbird**
* Nebari
* Sled
* Circular Queue
* [SparKV](https://github.com/uzyn/sparkv)

### Advantages and disadvantages of Database backends

#### [Darkbird](https://github.com/Rustixir/darkbird)  

##### Advantages

* Expiration: from vsn 6.0.0 support key expiry.

* In-memory: Data is stored in memory, with two modes (DiskCopies, RamCopies), the first persisting data to disk and reloading the data into memory after restart.
  * probably allows us to use it with WASM

* Concurrency: Uses a high-concurrent HashMap (DashMap) and doesn't require Mutex/RwLock for thread synchronization.

* Indexing: Supports indexing, allowing for dynamic decision-making about which document fields to index.

##### Disadvantages

* The developer from Iran, so we need to fork project.
* Uses asyncio which can bloat the size

#### [Nebari](https://github.com/khonsulabs/nebari)

##### Advantages

* Key-value storage: Keys can be any arbitrary byte sequence up to 65,535 bytes long. For efficiency, keys should be kept to smaller lengths. Values can be up to 4 gigabytes (2^32 bytes) in size.

* Flexible query options: Fetch records one key at a time, multiple keys at once, or ranges of keys.

* Pluggable low-level modifications: The Vault trait allows you to bring your own encryption, compression, or other functionality to this format. Each independently-addressible chunk of data that is written to the file passes through the vault.

* ACID-compliance

##### Disadvantages

* On start we need to specify database folder, It means, not compatible with WASM (browser)

``` rust
use nebari::{
    tree::{Root, Versioned},
    Config,
};

let database_folder = tempfile::tempdir().unwrap();
let roots = Config::default_for(database_folder.path())
    .open()
    .unwrap();
let tree = roots.tree(Versioned::tree("a-tree")).unwrap();
tree.set("hello", "world").unwrap();
```

* No key expiration.

#### [Sled](https://github.com/khonsulabs/nebari)

##### Advantages

* Key-value storage.

* Serializable (ACID) transactions.

* Has subscribing to Events that happen to keys that have the specified prefix. [link to method](https://docs.rs/sled/latest/sled/struct.Tree.html#method.watch_prefix).

* Durability: sled automatically fsyncs every 500ms by default.

* All reads and writes are non-blocking and async-friendly.

##### Disadvantages

* On start we need to specify database folder, It means, not compatible with WASM (browser).

```rust
let sled = sled::open("my_db").unwrap();
```

* No key expiration.

* Only Key-Value access.

#### Circular Queue / Circular Buffer

##### Advantages

* Stupid simple.

* Entities expiration based on the buffer capacity.

* Constant memory usage.

* In memory, compatible with WASM (browser).

##### Disadvantages

* Stupid simple.

* Access to entities by index in the buffer, not by key.

* Buffer capacity is constant.

#### [SparKV](https://github.com/uzyn/sparkv)

##### Advantages

* In memory

* Key-value storage.

* Support key expiration

* No external depenencies -- very small footprint

##### Disadvantages

* Has only one star in GitHub.

* Last commit 4 months ago (likely abandoned).

* TODO section has:
  * Documentations.
  * Support generic data types.

___

## Persistence (for stdout)
* rust4j
* log interface (send logs to external program like Log4j)

## Bootstrap properties

* **cedarling_log_type**

## Log Schema


| Name          | Description   | Type | 
| ------------- |---------------| ----- |
| **id**     | unique identifier for log message | string |
| **time**     | Time of decision | integer |
| **logkind** | `decision`, `system`, `metric` | string | 
| **request_id** | unique id of the request | string | 
| **pdp_id**  | unique id of cedarling | string |
| **application_id** | name of application from bootstrap properties | string | 
| **decision** | `ALLOW` or `DENY` | string | 
| **Principal** | Cedar principal | string |
| **Action** | Cedar Action | string | 
| **Resource** | Cedar Resource | string | 
| **Context** | Cedar Context | string | 
| **diagnostics** | Any resulting diagnostics | string | 
| **msg** | Any other message | string | 
___
# Cedarling log interface

Logging interface:

* `log_request(request: LogRequest)`
  * LogRequest it is a struct that holds all information about authorization request, [Log Schema section](.#log-schema)
  * is used for log authorization request

Watching logs interface:

* `register_watcher(watcher: func(&LogRequest))`
  * watcher is a function that will be called every time when new authorization request will be logged.
  * is used for tracking authorization requests in real time
  * _probably we need return wrapped structure with some ID to unregister watcher_
* `pop_logs() -> Vec<LogRequest>`
  * return all authorization requests that was logged and not evicted.

# Cedarling log types

In [Cedarling-Nativity-Plan Bootstrap properties](https://github.com/JanssenProject/jans/wiki/Cedarling-Nativity-Plan#bootstrap-properties) we have variable `CEDARLING_LOG_TYPE` that may contain next values:

* off
* memory
* std_out
* lock

## Log type `off`

This log type is do nothing. It means that all logs will be ignored.

## Log type `memory`

This log type holds all logs in database (in memory/or not) with some eviction policy.

## Log type `std_out`

This log type writes all logs to `stdout` or `stderr` (It should be discussed). Without storing or additional handling log messages.

For [note](https://www.gnu.org/software/libc/manual/html_node/Standard-Streams.html):

* **stdout** - _The standard output stream, which is used for normal output from the program._
* **stderr** - _The standard error stream, which is used for error messages and diagnostics issued by the program._

## Log type `lock`

This log type will send logs to the server (corporate feature). Will be discussed later.


# Cedarling Log design

By design, we have only one instance of the Cedarling application.
So we use the global variables.
When we initialize the Cedarling application, we also initialize the log system.

The log system is a singleton. We also use the `log` crate to handle the logs.

In the root of the project, `cedarling/src/lib.rs` we have the function `init` that initializes the whole application by calling appropriate `init` functions for each module.

In the Cedarling log system, we use the `log` module to handle the logs. And this module has `init_log` function, which is called in `init` function in the `cedarling` root module.

The function `init_log` takes a configuration struct as an argument and initializes the log system according to it.

Our custom logger will be initialized during the initialization of the log system. And set it to the global variable (but private) `GLOBAL_LOGGER` in the `log` module.

```rust
    static GLOBAL_LOGGER: OnceLock<LoggerFacade> = OnceLock::new();
```

The variable `GLOBAL_LOGGER` is a singleton. And can be initialized only once.
After initialization of the `GLOBAL_LOGGER` we register it in the `log` crate.

```rust
    let logger = LoggerFacade::from_config(config);
    
    let logger_ref = GLOBAL_LOGGER.get_or_init(|| logger);
    log::set_logger(logger_ref)?;
```

Our custom logger (`GLOBAL_LOGGER`, with type `LoggerFacade`) is a wrapper (*Facade pattern*) that allows to use of different loggers depending on the configuration and has the same interface for all the loggers.

For now, in the configuration, we have these log types:

* Off
* InMemory
* StdOut -- will be implemented later
* Lock -- will be implemented later

`Off` means that we don't want to log anything. So the implementation of this logger is trivial.

`StdOut` means that we want to log to `stdout`. And we can get the existing implementation.

`InMemory` means that we want to store logs in memory and pop them when the user wants.

## InMemory logger

This type of logger implements the `Log` trait from `log` crate. When `log` method is called, it converts the message record into JSON `Value` and pushes this to the `CircularBuffer`.

Also, the `InMemory` logger has a method that retrieves accumulated logs from the buffer and resets them. This method named `pop_logs`

`LoggerFacade` that wraps all loggers also has the method `pop_logs`. When we call this method, we get all accumulated logs in logger. But when initialized not the `InMemory` logger, we will get only an empty vector.

In the `log` module, we have a function `pop_logs`. It calls `pop_logs` of `GLOBAL_LOGGER` (`LoggerFacade` type), and returns accumulated logs if we have.

## Log interface for foreign programs

To init logger and the whole application we need to call the `init` function.
To get logs if the user wants, we need to call `pop_logs`. And the logs will be available in `pop_logs` only if the *logger type* is `InMemory`.

## Json encoder

Was implemented json encoder for log messages. It allows us to use same json log messages in `StdOut` and `InMemory` log type.

## Visual structure
![image](https://github.com/user-attachments/assets/53fd99d9-a799-4b4b-ae86-3fa15637b803)



