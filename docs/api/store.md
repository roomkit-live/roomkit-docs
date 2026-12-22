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

from roomkit_providers.store import SQLiteStore
from roomkit.testing import check_conversation_store


async def open_store() -> SQLiteStore:
    return SQLiteStore(":memory:")


asyncio.run(check_conversation_store(open_store))
```

Replace `open_store` with your adapter's factory. The checker calls
`await store.close()` before the next check and on failure. An assertion
identifies an unexpected result, and other errors propagate with the
name of the failing check. A successful run returns `None`.

## Validate writes before serialization

External stores can use `from roomkit.store import written` to apply the
same write rules as the built-in stores. Persist the **returned** value.
For example, call `event = written.event(event)` before encoding it.
Typed timestamps are normalized to UTC and metadata takes its JSON form.
Validate both the event and any change target before writing either one.
A `ValueError` identifies a field that cannot be stored.

Use `written.record` for other records and `written.binding` for channel
bindings. For partial writes use `written.room_metadata`,
`written.delivery_results` or `written.private_state`. Check standalone text
fields with `written.texts("a read marker", {"event_id": event_id})`.

## Store API

::: roomkit.store.ConversationStore

::: roomkit.store.InMemoryStore

::: roomkit_providers.store.SQLiteStore

::: roomkit_providers.store.SQLiteSchemaError

::: roomkit_providers.store.PostgresStore

::: roomkit_providers.store.PostgresSchemaError

::: roomkit_providers.store.PostgresAdvisoryLockManager
