---
'@e2b/python-sdk': patch
---

Fix `AsyncWatchHandle.stop()` so it can be awaited from `on_event` or `on_exit` without cancelling the callback.
