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

**Please note!** This config examples are incomplete. Probably you will need to add more middlewares there. These are more of conceptual examples.

#### Two web servers without DB usage

```yaml
# servers.yml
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


#### WoW-like Login + World servers

```yaml
# servers.yml
login_server:
  connection:
    host: 0.0.0.0
    port: 3386
    connection_type: tcp
  options:
    server_name: Login Server
    is_debug: false
  middlewares: !pipe
    - !fn native.network.read_into_buffer
    - !router
        LOGIN_CHALL: !fn native.test.mock_middleware
        LOGIN_PROOF: !fn native.test.mock_middleware
        REALMLIST: !fn native.test.mock_middleware
    - !fn native.network.write
  db_connection: sqlite

world_server:
  connection:
    host: 127.0.0.1
    port: 1234
    connection_type: tcp
  options:
    server_name: World Server
    is_debug: false
  middlewares: !pipe
    - !infinite_loop
        - !fn native.network.read_into_buffer
        - !fn native.crypto.decrypt
        - !router
            CMSG_AUTH_SESSION:
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
            CMSG_PLAYER_LOGIN:
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
            # ... rest opcodes
        - !fn native.crypto.encrypt
        - !fn native.network.broadcast
        - !fn native.network.write
  db_connection: sqlite
```

#### Proxy for MANGOS World Server

```yaml
mangos_world_proxy:
  connection:
    host: 127.0.0.1
    port: 9876
    connection_type: tcp
  options:
    server_name: Mangos World Proxy
    is_debug: false
  middlewares: !pipe
    - !fn native.network.read
    # here we can add debug middlewares to log input/output
    - !fn native.network.proxy
    - !fn native.network.write
  proxy:
    host: 127.0.0.1
    port: 8085
    connection_type: tcp

```