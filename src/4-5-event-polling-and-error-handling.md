# Event Dispatching and Error Handling

## Epoll-based Event Dispatching

Just like many other Linux services, SONiC uses epoll at its core for event dispatching:

 - Any class that supports event dispatching should inherit from `Selectable` and implement two key functions:
  - `int getFd()` — Returns the file descriptor for epoll to listen on. For most services this fd is used for Redis communication; the call to `getFd()` usually delegates to the Redis library.
  - `uint64_t readData()` — Reads data when an event arrives.
- Any objects that need to participate in event dispatching must register with the `Select` class. This class registers all `Selectable` objects' file descriptors with epoll and calls the `readData()` method when an event arrives.

Here's the class diagram:

![](assets/chapter-4/event-polling.png)

The core logic lives in the `Select` class, which can be simplified as follows:

```cpp
int Select::poll_descriptors(Selectable **c, unsigned int timeout, bool interrupt_on_signal = false)
{
    int sz_selectables = static_cast<int>(m_objects.size());
    std::vector<struct epoll_event> events(sz_selectables);
    int ret;

    while(true) {
        ret = ::epoll_wait(m_epoll_fd, events.data(), sz_selectables, timeout);
        // ...
    }
    // ...

    for (int i = 0; i < ret; ++i)
    {
        int fd = events[i].data.fd;
        Selectable* sel = m_objects[fd];

        sel->readData();
        // error handling here ...

        m_ready.insert(sel);
    }

    while (!m_ready.empty())
    {
        auto sel = *m_ready.begin();
        m_ready.erase(sel);
        
        // After update callback ...
        return Select::OBJECT;
    }

    return Select::TIMEOUT;
}
```

However, this raises the question: where is the callback? As mentioned, `readData()` only reads the message and stores it in a pending queue for processing. The real processing needs to call `pops()`. So at which point does every upper-level message handler get called?

Here, let's look back at `portmgrd`'s `main` function. From the simplified code below, we can see—unlike a typical event loop, SONiC does not handle events with callbacks; the outermost event loop directly calls the handlers:

```cpp
int main(int argc, char **argv)
{
    // ...

    // Create PortMgr, which implements Orch interface.
    PortMgr portmgr(&cfgDb, &appDb, &stateDb, cfg_port_tables);
    vector<Orch *> cfgOrchList = {&portmgr};

    // Create Select object for event loop and add PortMgr to it.
    swss::Select s;
    for (Orch *o : cfgOrchList) {
        s.addSelectables(o->getSelectables());
    }

    // Event loop
    while (true)
    {
        Selectable *sel;
        int ret;

        // When any of the selectables gets signaled, `select()` will call
        // `readData()` to fetch all events, then return.
        ret = s.select(&sel, SELECT_TIMEOUT);
        // ...

        // Then we call `execute()` explicitly to process all events.
        auto *c = (Executor *)sel;
        c->execute();
    }
    return -1;
}
```

## Error Handling

Another important aspect of event loops is error handling. For example, if a Redis command fails, the connection is broken, or some other failure occurs, what will happen to our services?

SONiC's error handling is simple: code throws exceptions (for example, when fetching command results). The event loop catches these exceptions, logs them, and continues:

```cpp
RedisReply::RedisReply(RedisContext *ctx, const RedisCommand& command)
{
    int rc = redisAppendFormattedCommand(ctx->getContext(), command.c_str(), command.length());
    if (rc != REDIS_OK)
    {
        // The only reason for error is REDIS_ERR_OOM (out-of-memory)
        // Reference: https://github.com/redis/hiredis/blob/master/hiredis.c
        throw bad_alloc();
    }

    rc = redisGetReply(ctx->getContext(), (void**)&m_reply);
    if (rc != REDIS_OK)
    {
        throw RedisError("Failed to redisGetReply with " + string(command.c_str()), ctx->getContext());
    }
    guard([&]{checkReply();}, command.c_str());
}
```

There is no specific code here for statistics or telemetry, so monitoring is limited. Data errors (for example, partial writes leading to corrupted data) should also be considered. In some cases, restarting `*syncd` or `*mgrd` services may fix issues because many databases (such as `APPL_DB`) are cleared and the services perform a full sync on startup.

# References

1. [SONiC Architecture][SONiCArch]  
2. [GitHub repo: sonic-swss][SONiCSWSS]  
3. [GitHub repo: sonic-swss-common][SONiCSWSSCommon]

[SONiCArch]: https://github.com/sonic-net/SONiC/wiki/Architecture  
[SONiCSWSS]: https://github.com/sonic-net/sonic-swss  
[SONiCSWSSCommon]: https://github.com/sonic-net/sonic-swss-common