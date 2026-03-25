## **feat(contract-v2): Migration event hook for V1→V2 stream upgrade**

### **Overview**

This PR implements the contract and backend event hook for stream migrations from V1 to V2 (Issue #481). The migration event allows the indexer to atomically link V1 and V2 stream records when a user upgrades their stream.

**Key features:**
- Defines `MigrationEvent` enum in V2 contract types
- Emits event with topic `Symbol("migrate")` and complete payload: `(v1_stream_id, v2_stream_id, sender, remaining_balance, timestamp)`
- Event is emitted inside the atomic `migrate_stream` transaction
- Backend indexer decodes and processes migration events to atomically update V1 record as migrated and create corresponding V2 record

---

### **Changes**

#### **Modified Files**

| File | Changes |
|------|---------|
| `contracts/Contract-V2/src/types.rs` | Added `MigrationEvent` enum; updated `StreamMigratedEvent` struct with correct field names and order |
| `contracts/Contract-V2/src/lib.rs` | Updated event emission in `migrate_stream` to use "migrate" topic and new payload format |
| `backend/src/indexer/dual-version-ingestor.ts` | Extended `RawStreamPayload` interface to decode migration event fields; enhanced `handleMigration` to extract v1/v2 IDs, sender, and remaining balance |

---

### **Technical Implementation**

#### **Contract-V2 Event Definition**

```rust
#[contracttype]
#[derive(Clone, Debug)]
pub enum MigrationEvent {
    Migrate,
}

#[contracttype]
#[derive(Clone, Debug)]
pub struct StreamMigratedEvent {
    pub v1_stream_id: u64,
    pub v2_stream_id: u64,
    pub sender: Address,
    pub remaining_balance: i128,
    pub timestamp: u64,
}
```

Emitted within `migrate_stream` transaction:
```rust
env.events().publish(
    (symbol_short!("migrate"), caller.clone()),
    StreamMigratedEvent {
        v1_stream_id,
        v2_stream_id,
        sender: v1_stream.sender.clone(),
        remaining_balance: remaining,
        timestamp: now,
    },
);
```

#### **Backend Indexer Processing**

The indexer now:
1. Detects "migrate" action from event topic
2. Decodes payload to extract: `v1_stream_id`, `v2_stream_id`, `sender`, `remaining_balance`
3. Executes atomic Prisma transaction:
   - Updates V1 stream record: `migrated = true`
   - Creates V2 stream record with correct amount derived from `remaining_balance`
4. Logs migration with all key identifiers for auditability

---

### **Event Payload Format**

| Field | Type | Description |
|-------|------|-------------|
| `v1_stream_id` | u64 | Original V1 stream identifier |
| `v2_stream_id` | u64 | New V2 stream identifier |
| `sender` | Address | Sender address (from V1 stream) |
| `remaining_balance` | i128 | Amount remaining to stream in V2 |
| `timestamp` | u64 | Ledger timestamp of migration |

---

### **Testing**

- Verify event is emitted when `migrate_stream` is called with valid V1 stream
- Confirm indexer processes event and atomically updates both V1 (migrated=true) and creates V2 record
- Verify remaining balance is correctly calculated and transferred to V2
- Check audit logs show migration with all stream IDs and amounts

---

### **Labels**

- `[Contract-V2] Events Easy`
- `[Backend] Indexing Medium`

---

### **Related Issues**

Closes #481
