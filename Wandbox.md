# `Wandbox`
Class for accessing Wanderbox API endpoints. Can be initialized to create a session unique to an instance, or use the class variable instance.

## `Wandbox.session`
`ClientSession` instance from `aiohttp`.

## `Wandbox.url`
Root url for the Wandbox API `https://wandbox.org/api/`.

## `Wandbox.connect()`
Instantiates the class variable `Wandbox.session`.

## `Wandbox.close()`
Terminates the HTTP connection handled by `Wandbox.session`.

## `Wandbox.fetch_list(**kwargs)`
Fetches all compiler information as provided by `https://wandbox.org/api/list.json`.

