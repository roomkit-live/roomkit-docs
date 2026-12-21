# Store

Keyed proactive voice delivery uses atomic voice reservations in addition to
event storage. Built-in stores implement claim and conditional completion;
SQLite and Postgres preserve these receipts across restart until room deletion.
Custom stores must implement the same contract before accepting keyed voice
injection. See [voice idempotency](../guides/delivery.md#voice-idempotency-and-uncertainty).

## Check a custom store

Run the same contract checks as RoomKit's built-in stores. Supply an async
factory that opens a fresh, empty store each time. The checks write and
delete records with fixed IDs. **Use a test database.** For persistent
adapters, create a separate file or schema per call.

```python
import asyncio

from roomkit.store import SQLiteStore
from roomkit.testing import check_conversation_store


async def open_store() -> SQLiteStore:
    return SQLiteStore(":memory:")


asyncio.run(check_conversation_store(open_store))
```

Replace `open_store` with your adapter's factory. The checker calls
`await store.close()` before the next check and on failure. An assertion
identifies an unexpected result, and other errors propagate with the
name of the failing check. A successful run returns `None`.

## Store API

::: roomkit.store.ConversationStore

::: roomkit.store.InMemoryStore

::: roomkit.store.SQLiteStore

::: roomkit.store.SQLiteSchemaError

::: roomkit.store.PostgresStore
