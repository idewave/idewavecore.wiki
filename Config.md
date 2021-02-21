Basic format of config similar to next:

```yaml
settings:
  servers: !inject config_dir/servers.yml
  db_connections:
    sqlite:
      host: ~
      username: ~
      password: ~
      # default mysql 3306, postgresql 5432, sqlite don't need port
      port: ~
      # currently allowed: mysql, postgresql, sqlite
      dialect: sqlite
      # supported drivers:
      # mysql: mysqlconnector, pymysql, pyodbc
      # postgresql: psycopg2, pg8000, pygresql
      driver: ~
      # to use with sqlite this should be absolute db path
      # can be empty to keep db in memory (sqlite only)
      db_name: ~
      charset: ~

```

`!inject` is special tag that allow to inject another yaml file. This way you can split large config into smaller. For this case `servers.yml` will be next:

```yaml
sample_server:
  connection:
    host: 1.2.3.4
    port: 1234
    # possible values: tcp, websocket
    connection_type: tcp
  # optional
  proxy:
    host: ~
    port: ~
    # possible values: tcp, websocket
    connection_type: tcp
  options:
    server_name: Sample Server
    is_debug: false
  middlewares: !pipe
    - !fn native.test.mock_middleware
    - !fn native.test.mock_middleware
    - !infinite_loop
        - !fn native.test.mock_middleware
        - !fn native.test.mock_middleware
        - !fn native.test.mock_middleware
        - !router
            ROUTE_1: !fn native.test.mock_middleware
            ROUTE_2: !fn native.test.mock_middleware
            ROUTE_3:
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
              - !fn native.test.mock_middleware
  # optional
  db_connection: sqlite
```

`!pipe` is special tag that allow to connect all callables in nested list into pipe. Actually it's a function that process each middleware in loop and pass storages to each middleware.

`!fn` is special tag that allow to import middleware by path. When you use native middleware from framework (see `middlewares` dir) you will need to add `native.` prefix into path. For custom middleware just use its path. To create custom middleware just create `middlewares` dir in root of your project and follow same structure as framework `middlewares` dir has. For details see [Middlewares](https://github.com/idewave/idewavecore/wiki/Middlewares) wiki section.

`!infinite_loop` is special tag that allow to wrap nested middlewares into infinite (while True) loop. This can be used to create persistent connections. Implicitly wraps middlewares into pipe.

`!router` is special tag that allow to create conditional pipe. To select which pipe should be processed you need to pass `route` key from one of previous middleware. Router can be used to create routed web-page or MMO RPG server with opcodes map and so on.

**Please note!** You can remove optional parts from config.