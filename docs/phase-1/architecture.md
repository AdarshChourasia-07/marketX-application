# MarketX

MarketX is a microservices-based market and trading simulation platform.
The platform provides stock market data simulation, order placement,
trade execution, portfolio tracking and wallet management.

The system is designed using Spring Boot, Spring Cloud and Apache Camel.

## Microservices

1. marketx-api-gateway
2. marketx-auth-service
3. marketx-user-wallet-service
4. marketx-market-data-service
5. marketx-order-service
6. marketx-trade-portfolio-service

## Service Responsibilities

### marketx-api-gateway
- Acts as a single entry point for all client requests
- Performs JWT validation
- Routes requests to internal services

### marketx-auth-service
- User registration
- User authentication
- JWT token generation

### marketx-user-wallet-service
- User profile access
- Wallet balance management
- Wallet transactions

### marketx-market-data-service
- Stock master data
- Market price simulation
- Candlestick generation
- Trading hours management

### marketx-order-service
- Order placement
- Order validation
- Order state management

### marketx-trade-portfolio-service
- Trade execution
- Portfolio updates
- Profit and loss calculation

## Communication

- Client communicates only through API Gateway
- Services communicate using REST (OpenFeign)
- User identity is propagated using JWT
- Each service owns its own database

