Basically each middleware is async function. To work properly midllewares should be connected into pipe. Basic middleware structure:

```python
from idewavecore.session import Storage, ItemFlag


async def sample_middleware(**kwargs):
    global_storage: Storage = kwargs.pop('global_storage')
    server_storage: Storage = kwargs.pop('server_storage')
    session_storage: Storage = kwargs.pop('session_storage')

    session_storage.set_items([
        {
            'key1': {
                'value': 'some_tmp_value'
            }
        },
        {
            'key2': {
                'value': 'some_persistent_value',
                'flags': ItemFlag.PERSISTENT
            }
        },
        {
            'key3': {
                'value': 'some_persistent_constant_value',
                'flags': ItemFlag.PERSISTENT | ItemFlag.FROZEN
            }
        },
        {
            'key4': {
                'value': 'some_constant_value',
                'flags': ItemFlag.FROZEN
            }
        }
    ])

    value_of_key3 = session_storage.get_value('key3')
```

Each middleware has access to all storages. When you call `set_items` you will create special Item that will be referenced by `key`. You can modify Item's properties by passing flag. You can combinate flags.

Currently there two flags: PERSISTENT (prevent Item from remove and this way same Item can be accessed by `key` on next request) and FROZEN (Item still can be removed at the end of request but cannot be changed).

### Create your own middleware

Just create `middlewares` dir in root of your project. Next you will need to create file with middlewares inside this dir. To import your middleware within [config](https://github.com/idewave/idewavecore/wiki/Config) you will need to use `!fn` special tag:

```yaml
!fn <your_file_name>.<your_function_name>
```

Import path is similar to python import format (module parts splitted by dot notation). `middlewares` dir should not be included into path (will be included automatically).