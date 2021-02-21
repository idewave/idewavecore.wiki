Basic code to use inside your project:

```python
import asyncio

from idewavecore import Assembler
from idewavecore.session import Storage

if __name__ == '__main__':
    loop = asyncio.get_event_loop()
    global_storage = Storage()

    assembler = Assembler(
        global_storage=global_storage,
        config_path='settings.yml'
    )

    servers = assembler.assemble()
    for server in servers:
        server.start()

    loop.run_until_complete(
        asyncio.gather(*[server.get() for server in servers])
    )

    try:
        loop.run_forever()
    except KeyboardInterrupt:
        pass
    finally:
        loop.close()
```

### Config examples

#### Two web servers without DB usage

This is servers.yml part. To see full config example see [this page](https://github.com/idewave/idewavecore/wiki/Config).

```yaml
ws_echo_server:
  connection:
    host: 127.0.0.1
    port: 9998
    connection_type: websocket
  options:
    server_name: Websocket Echo Server
    is_debug: false
  middlewares: !pipe
    - !infinite_loop
        - !fn native.network.read_into_buffer
        - !fn native.parsers.parse_http
        - !fn native.network.write

routed_server:
  connection:
    host: 127.0.0.1
    port: 9999
    connection_type: tcp
  options:
    server_name: Routed Server
    is_debug: false
  middlewares: !pipe
    - !router
        ROUTE_1: !fn native.test.mock_middleware
        ROUTE_2: !fn native.test.mock_middleware
        ROUTE_3:
          - !fn native.test.mock_middleware
          - !fn native.test.mock_middleware
          - !fn native.test.mock_middleware
```