# Payments

The Payments section provides endpoints for tracking fund pay-ins, and for viewing, initiating, modifying, and cancelling fund withdrawal (payout) requests to your registered bank account.

## Endpoints

### Get Payins

Retrieve the most recent fund deposit (pay-in) transactions for the authenticated user, including amount, mode, status, and bank details.

### Get Payouts

Retrieve the most recent fund withdrawal (payout) transactions for the authenticated user, including amount, mode, status, and estimated completion time.

### Get Payout Modes

Fetch available withdrawal modes (NEFT, IMPS) along with eligibility, and minimum/maximum withdrawal limits for the authenticated user.

### Payout Request

Initiate a fund withdrawal to your primary registered bank account via NEFT (Standard) or IMPS (Instant).

### Modify Payout

Update the amount of an existing pending withdrawal request that is still in `RECEIVED` status.

### Cancel Payout

Cancel a pending withdrawal request that is still in `RECEIVED` status. IMPS requests cannot be cancelled once initiated.
