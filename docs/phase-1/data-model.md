## Auth Service

USER
- id (PK)
- email
- password_hash
- role
- status
- created_at

## User Wallet Service

WALLET
- wallet_id (PK)
- user_id
- balance
- updated_at

WALLET_TRANSACTION
- id (PK)
- wallet_id
- type
- amount
- reference_id
- created_at

## Market Data Service

STOCK
- id (PK)
- symbol
- name
- exchange
- active

STOCK_PRICE
- id (PK)
- stock_id
- price
- timestamp

CANDLE
- id (PK)
- stock_id
- open
- high
- low
- close
- interval
- timestamp

## Order Service

ORDER
- id (PK)
- user_id
- stock_id
- side
- order_type
- price
- quantity
- status
- created_at

## Trade Portfolio Service

TRADE
- id (PK)
- order_id
- user_id
- stock_id
- price
- quantity
- executed_at

PORTFOLIO
- id (PK)
- user_id
- stock_id
- quantity
- avg_price
- updated_at

