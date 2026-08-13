# Mutual Fund

Mutual Fund API endpoints enable developers to access mutual fund order history, order status, SIP registrations, and holdings. All endpoints require OAuth2 authorization and mutual fund routes must be enabled for your API subscription.

## Endpoints

### Get Order Book

Retrieve a paginated list of mutual fund orders for the user, filterable by order status and transaction type.

### Get Order Details

Retrieve the status and full details of a specific mutual fund order by its order ID.

### Get Order SIPs

Retrieve a paginated list of mutual fund SIP registrations for the user, including active and paused SIPs.

### Get Holdings

Retrieve the list of mutual fund holdings in the user's portfolio, including units, NAV, and unrealized profit/loss.
