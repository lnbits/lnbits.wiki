# Load Tests across different LNbits versions
Testing the load on LNbits core. This does not include extension functionality.

## Prerequisites
 - increase `Rate Limiter` in settings to 100000

## Test Scenarios
Different test scenarios that cover the usual interaction of the users with the application

### Scenario 01 (regular user flow):
This is a regular user that sends and receive a moderate amount of payments (around 20 during the tests).
The test starts a number of `XXX` users in parallel and analyzes how the system behaves (`XXX` can vary from 10 to 10 000).
There is ramp-up period (users login at one second one after another). There also exists a `think time` (usually 1 sec) between different users actions. 

**Steps (set-up phase)**:
 - Register User
 - Get User details (as done from the UI)
 - Logout User
 - Top-up wallet of freshly registered users
 
**Steps (test phase)**:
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

### Scenario 2 (heavy user)
This user has a many wallets and many payments in each wallet.
The parallel requests do not simulate real user actions, but are more similar to API calls from different systems.

**Steps (set-up phase)**:
 - the user is already created, it has a large number of wallets and of payments (a loadtest DB is maintained for this)

**Steps (test phase)**:
 - Login User
 - Get User details
 - Create New Wallet


## Load Test Runs

Results for different test runs.

### Scenario 01
| Result                               | LNbits<br>version | DB Type | System  | Number <br>of Users | Existing <br>Users<br>Count | Existing<br>Payments<br>Count | Think<br>Time<br>(sec) |
|--------------------------------------|-------------------|---------|---------|---------------------|-----------------------------|-------------------------------|------------------------|
|                                      |                   | SQLite  | Macbook | 10                  | 0                           | 0                             | 1                      |
|                                      |                   | SQLite  | Macbook | 100                 | 0                           | 0                             | 1                      |
|                                      |                   |         |         | 200                 |                             |                               |                        |
|                                      |                   |         |         |                     |                             |                               |                        |

## Results

