# Optimizations I think I can do from start

1. Small Components
2. Split Code (Detail And Episode Components can be loaded by Import())
3. Virtualized List in Grid View and Episodes List
4. Layout for Detail and Episode because the Side Panel is on both Components, so with a layout I would need to load one Side Panel and is easier to maintain
5. The global status loading is saved in another context so it won't affect others components, for now only header
6. I could prefetch the episodes when the user do a mouse hover on the podcaster
7. Episodes are going to be saved in the cache, the limit for now is 200, it is a lot and are going to be save in cache, so I will keep only the episodes for 5 podcaster. When a podcaster is cached, it check how many are, and if is 5, it will delete the older one.
