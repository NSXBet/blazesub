<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-hero-dark.svg">
  <img src=".github/assets/banner-hero-light.svg" alt="blazesub: publish and subscribe inside one Go program. Typed messages by topic, with wildcards. No broker, no network, no storage. For Go 1.24.1 or newer, with any message type and the + and # wildcards. MIT license." width="100%">
</picture>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a>&nbsp;·&nbsp;
  <a href="#delivery"><b>Delivery</b></a>&nbsp;·&nbsp;
  <a href="#topics"><b>Topics</b></a>&nbsp;·&nbsp;
  <a href="#configuration">Configuration</a>&nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a>&nbsp;·&nbsp;
  <a href="#development">Development</a>&nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

# blazesub

A Go library that sends messages between the parts of one program, by topic, with the `+` and `#` wildcards of MQTT. It is not a message broker: nothing leaves the process, and nothing is stored.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-quick-start-dark.svg">
  <img src=".github/assets/section-quick-start-light.svg" alt="Quick start: blazesub / install, subscribe, publish" width="100%">
</picture>

## Quick start

It needs Go 1.24.1 or newer:

```sh
go get github.com/NSXBet/blazesub
```

This code prints `sensors/kitchen/temperature 22.5`:

```go
bus, _ := blazesub.NewBusOf[float64](blazesub.Config{}) // check both errors in your code
sub, _ := bus.Subscribe("sensors/+/temperature")

done := make(chan struct{})
sub.OnMessage(blazesub.MessageHandlerFunc[float64](func(msg *blazesub.Message[float64]) error {
	fmt.Println(msg.Topic, msg.Data)
	close(done)
	return nil
}))

bus.Publish("sensors/kitchen/temperature", 22.5)
<-done
```

- **The type is yours.** `NewBusOf[T]` takes any type, and the handler receives it without serialization. `NewBus` is the same for `[]byte`.
- **The wait is needed.** `Publish` returns before the handler runs. Without `<-done`, the program can end first.
- **Metadata is optional.** Pass a map as the last argument, `bus.Publish(topic, data, map[string]any{"unit": "celsius"})`, and read `msg.Metadata`.
- **To stop receiving**, call `sub.Unsubscribe()`.

The [API reference](https://pkg.go.dev/github.com/NSXBet/blazesub) has more examples, and the tests run them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-delivery-dark.svg">
  <img src=".github/assets/section-delivery-light.svg" alt="Delivery: blazesub / what the bus does not promise" width="100%">
</picture>

## Delivery

Each message goes to every subscription that matches, at most once. The bus never tries again, and it does not tell you when a message is lost.

| When                                               | What happens                                                                                                           |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Nobody subscribes to the topic                     | The message is gone. A later subscriber does not get it                                                                |
| Messages arrive in a certain order                 | The handlers can see them in another order, even in one subscription                                                   |
| A new message comes before a handler ends          | The same handler runs again at the same time, so make it safe for concurrent use                                       |
| A handler is slow                                  | `Publish` does not wait. On a topic with more than 10 subscribers, a slow handler [delays the others](#how-it-works)   |
| Every worker of the [pool](#configuration) is busy | The message is dropped, without an error or a log line                                                                 |
| A handler returns an error                         | The bus ignores it. Log it in the handler                                                                              |
| A handler panics                                   | With direct goroutines, the program stops. The pool recovers, and logs the panic only when its value is an `error`     |
| You call `Unsubscribe`                             | Messages on the way that did not reach the handler yet are skipped                                                     |
| You call `Close`                                   | It does not wait for the handlers. The pool drops what you publish later, and direct goroutines continue to deliver it |

Three rules keep you out of trouble:

- **Subscribe first, then publish.** Call `Subscribe` and `OnMessage` before anything publishes on the topic. Between the two calls messages are lost, and `OnMessage` is a data race with `Publish`. A `Subscribe` at the same moment as a `Publish` can also, rarely, leave a subscription that never receives anything.
- **Do not subscribe and unsubscribe at the same time.** On the same topic, this can also leave a new subscription without messages. Put one mutex around both calls.
- **Do not change a message in a handler.** All the subscribers receive the same pointer, with the same metadata map.

To stop without losing messages, stop publishing, wait for the handlers, and then close:

```go
deadline := time.Now().Add(5 * time.Second)
for bus.InflightMessagesCount() > 0 && time.Now().Before(deadline) {
	time.Sleep(time.Millisecond)
}
bus.Close()
```

Keep the deadline: a message that the pool dropped stays in this count.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-topics-dark.svg">
  <img src=".github/assets/section-topics-light.svg" alt="Topics: blazesub / levels and wildcards" width="100%">
</picture>

## Topics

A topic is text in levels, separated by `/`. A subscription is a topic, or a filter with wildcards:

| Filter                  | Receives                                             | Does not receive                                          |
| ----------------------- | ---------------------------------------------------- | --------------------------------------------------------- |
| `sensors/kitchen`       | `sensors/kitchen`                                    | `Sensors/kitchen`                                         |
| `sensors/+/temperature` | `sensors/kitchen/temperature`                        | `sensors/temperature`, `sensors/kitchen/oven/temperature` |
| `sensors/#`             | `sensors`, `sensors/kitchen`, `sensors/kitchen/oven` | `alarms/kitchen`                                          |
| `#`                     | Every topic, also the ones that start with `$`       |                                                           |

- **A wildcard is a whole level.** `kitchen+` is plain text. `#` goes last, and the bus ignores what comes after it.
- **Nothing checks your text.** `Subscribe("")` panics, and `Publish` ignores an empty topic. For text from outside, use `NewTopicFilter()`: `Validate` checks a filter, and `ValidateTopic` a topic. They are stricter than the bus: letters, digits, `_` and `-` only, and never both wildcards in one filter.
- **Do not end a topic with `/`.** `sensors/` can count as `sensors` or not, depending on the other subscriptions.
- **Keep the number of topics small.** When a wildcard matches, the bus remembers each different topic, without a limit. With an identifier in the topic, such as an order number, the memory grows with every new one. Put the identifier in the message.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-configuration-dark.svg">
  <img src=".github/assets/section-configuration-light.svg" alt="Configuration: blazesub / goroutines or a pool" width="100%">
</picture>

## Configuration

One choice matters: who runs the handlers.

- **Direct goroutines**, with `Config{}`: every message starts new goroutines. The bus drops nothing, but handlers that are stuck pile up without a limit.
- **Worker pool**, with `NewConfig()` or `NewBusWithDefaultsOf[T]()`: up to 20,000 goroutines run the handlers. A message that finds all of them busy is dropped.

| Field                        | Default | What it does                                                                                                                                   |
| ---------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `UseGoroutinePool`           | `false` | `true` uses the worker pool. `NewConfig()` returns `true`                                                                                      |
| `WorkerCount`                | 20,000  | The size of the pool. A smaller number counts as 20,000                                                                                        |
| `MaxConcurrentSubscriptions` | 10      | Up to this number of subscribers on a topic, the handlers run in parallel. Above it, they run one after another. A smaller number counts as 10 |
| `ExpiryDuration`             | 1 s     | How long a worker of the pool can be idle before it ends                                                                                       |
| `Logger`                     | Zap     | A [`logr.Logger`](https://pkg.go.dev/github.com/go-logr/logr). The only thing logged is a panic in the pool                                    |

`PreAlloc` and `MaxBlockingTasks` have no effect today.

A higher `MaxConcurrentSubscriptions` protects the subscribers from each other, and each `Publish` costs more. The [guide](USER_GUIDE_MAX_CONCURRENT_SUBS.md) has the benchmarks behind this trade.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-how-it-works-dark.svg">
  <img src=".github/assets/section-how-it-works-light.svg" alt="How it works: blazesub / find, deliver, locks" width="100%">
</picture>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/diagram-delivery-dark.svg">
  <img src=".github/assets/diagram-delivery-light.svg" alt="Ten run together. Eleven wait in line. Publish finds the subscribers of the topic and returns before the handlers run. With up to 10 subscribers, each handler has its own goroutine: they start together, and a slow handler delays nobody. With more than 10, one goroutine calls the handlers one after another, and the ones after a slow handler wait for it. MaxConcurrentSubscriptions moves the limit of 10 up." width="100%">
</picture>

- **Find.** The filters live in a tree with one node per level, and the exact topics also in a map. The bus remembers the result for a topic, so the next `Publish` on it does not walk the tree again.
- **Deliver.** Up to 10 subscribers, each handler has its own goroutine. From 11 on, one goroutine calls them all in turn. With the pool, a panic there also ends the turn, and the subscribers after it miss the message.
- **Locks.** The bus has no lock of its own. Its maps are from [xsync](https://github.com/puzpuzpuz/xsync): a read takes no lock, and a write locks a small part of the map. So a `Publish` on a known topic takes no lock with direct goroutines. The pool, from [ants](https://github.com/panjf2000/ants), takes a short one for each task.

[BENCHMARK.md](BENCHMARK.md) has these costs inside the bus, on an Intel Core i9-14900KF. They were not measured again for this page:

| Step                                  | Time      | Allocations |
| ------------------------------------- | --------- | ----------- |
| Find the subscribers of a known topic | 5 to 6 ns | 0           |
| `Publish`, direct goroutines          | 901 ns    | 10          |
| `Publish`, worker pool                | 1,830 ns  | 6           |

The `Publish` rows have 5,000 subscriptions, and are the time until the call returns. To measure on your machine, in a clone:

```sh
go test -run='^$' -bench='WildcardMatching|FindMatching|BenchmarkBusVsMQTT$' -benchmem .
```

Which mode is faster depends on your handlers and on the number of subscribers, so measure your own case.

| To read about                                     | Open                                             |
| ------------------------------------------------- | ------------------------------------------------ |
| More examples of each kind of bus and handler     | [User guide](USER_GUIDE.md)                      |
| The two modes, and how to measure your workload   | [Performance guide](PERFORMANCE.md)              |
| Why `Unsubscribe` removes empty nodes of the tree | [Design note](docs/subscription_trie_cleanup.md) |

Where a guide gives another default, the [table above](#configuration) is what the code does.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-development-dark.svg">
  <img src=".github/assets/section-development-light.svg" alt="Development: blazesub / test, measure, release" width="100%">
</picture>

## Development

You need Go and [golangci-lint](https://golangci-lint.run/). The test targets install [gotestsum](https://github.com/gotestyourself/gotestsum) when it is missing.

| Command          | What it does                                              |
| ---------------- | --------------------------------------------------------- |
| `make unit`      | Runs the tests                                            |
| `make race`      | Runs the tests with the race detector                     |
| `make race-many` | The same, 20 times                                        |
| `make bench`     | Runs every benchmark, which takes some minutes            |
| `make lint`      | Runs golangci-lint, and changes the files that it can fix |

CI runs the lint and the tests with the race detector on each pull request, and compares the benchmarks with `main`. Two tests in `inflightmessages_test.go` depend on timing and can fail on your machine. CI skips them when this happens.

Read [CONTRIBUTING.md](.github/CONTRIBUTING.md) before a pull request. To release, push a tag such as `v0.5.0`: the workflow creates the GitHub release and asks pkg.go.dev to load the version.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-license-dark.svg">
  <img src=".github/assets/section-license-light.svg" alt="License: blazesub / MIT" width="100%">
</picture>

## License

MIT. See [LICENSE](LICENSE).
