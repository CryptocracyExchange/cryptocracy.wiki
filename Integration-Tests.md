## Wallets
- On startup, the wallets service should subscribe for 'wallet-transfer-out' events.
- On startup, the wallets service should subscribe for 'wallet-create' events.
- On a 'wallet-transfer-out' event, callback should be called with transaction data.
- On a 'wallet-create' event, callback should be called with wallet data.