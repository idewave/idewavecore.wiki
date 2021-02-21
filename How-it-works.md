You create `yml` config with custom name where you describe all your servers. Next you will pass it to Assembler that will parse config and build servers.

All servers are connected by global storage. This storage passes from root scope of application and can be accessed from any application's part where it's imported.

![Flow Chart](https://github.com/idewave/idewavecore/blob/primary/docs/wiki/images/flow.png)

Each server has own server storage where keep all connections. Also each server contains own set of middlewares. Each middleware is async function that has access to any storage passed from server. Middlewares can communicate between each other by read/write from storages.

Each connection generate session storage. This type of storage contains client session data and can't be accessed from outside.