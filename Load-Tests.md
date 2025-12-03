# Load Tests across different LNbits versions
Testing the load on LNbits core. This does not include extension functionality.

## Prerequisites
 - increase `Rate Limiter` in settings to 100000

## Test Scenarios
Different test scenarios that cover the usual interaction of the users with the application

### Scenario 01:

Steps (set-up phase):
 - Register User
 - Get User details (as done from the UI)
 - Logout User
 - Top-up wallet of freshly registered users
 
Steps (test phase):
 - Login User
 - Get User details
 - Create New Wallet
 - Repeat XXX times:
    - [user] Get Enabled Extensions
    - [user] Get BTC Price 
    - [user] Create Invoice
    - [user] Pay Invoice
    - [user] Search Payments (in one wallet)
    - [user] Search Payments (across all wallets - Payments page)
    - [user] Get All Extensions
 - Logout