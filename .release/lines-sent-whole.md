---
bump: minor
---
Requests and responses of any size arrive whole. `call()`, `createDoorHandlers` and `createInterposerHandlers` keep what one socket write did not take and send it when the socket drains, and a multi-byte character cut between two received chunks is no longer damaged. Both handler sets now return a `drain` handler, so pass the whole returned object to `Bun.listen`. `./protocol` also exports the helpers `writeLine`, `flushPendingWrite` and `decodeChunk`.
