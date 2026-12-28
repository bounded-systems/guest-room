---
bump: patch
---
`prepareSocket` removes only a socket. If the path holds an ordinary file or a folder, it throws and leaves it alone.
