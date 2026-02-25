# LockStream Contract

A token streaming contract that supports gradual asset release over time,
with optional lock periods before withdrawals become available.

## Key Functions
- `create-stream` — Initialize a new token stream
- `withdraw-stream` — Claim available streamed tokens
- `pause-stream` — Temporarily halt token streaming
- `cancel-stream` — Terminate a stream and settle balances
- `get-stream-details` — Retrieve stream configuration and status

Designed for payroll systems, vesting models,
DAO contributor payments, and subscription payouts.
