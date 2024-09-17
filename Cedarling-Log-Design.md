## Goals
* Automatic memory mangement (expiration)
* Does not block authz decisions
* Searchable / Filterable

## Possible Database backends
* **Darkbird**
* Nebari
* Sled
* Circular Queue

## Persistence (for stdout)
* rust4j
* log interface (send logs to external program like Log4j)

## Bootstrap properties

* **cedarling_log_type**

## Log Schema


| Name          | Description   | Type | 
| ------------- |---------------| ----- |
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

# Cedarling Log design

By design, we have only one instance of the Cedarling application.
So we use the global variables.
When we initialize the Cedarling application, we also initialize the log system.

The log system is a singleton. We also use the `log` crate to handle the logs.

In the root of the project `cedarling/src/lib.rs` we have the function `init` that initializes the whole application by calling appropriate `init` functions for each module.

In the Cedarling log system, we use the `log` module to handle the logs. And this module has `init_log` function which is called in `init` function in the `cedarling` root module.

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

Our custom logger (`GLOBAL_LOGGER`, with type `LoggerFacade`) is a wrapper (*Facade pattern*) that allows to use of different loggers depending on the configuration and has the same interface for all of the loggers.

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



