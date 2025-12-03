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
|https://github.com/lnbits/lnbits/wiki/Load-Tests#test-run-0001| 1.4.0             | SQLite  | Macbook | 10                  | 0                           | 0                             | 1                      |
|                                      | 1.4.0             | SQLite  | Macbook | 100                 | 0                           | 0                             | 1                      |
|                                      |                   |         |         | 200                 |                             |                               |                        |
|                                      |                   |         |         |                     |                             |                               |                        |

## Results
### Test Run 0001

| [user] Login                  | 10   | 241 | 238 | 252 | 252 | 256  | 228 | 256  | 0.000% | 1.08178  | 1.10  | 0.00 |
|-------------------------------|------|-----|-----|-----|-----|------|-----|------|--------|----------|-------|------|
| [user] Get User Details       | 10   | 11  | 10  | 16  | 16  | 19   | 7   | 19   | 0.000% | 1.11037  | 0.92  | 0.00 |
| [user] New Wallet             | 210  | 82  | 13  | 31  | 36  | 3033 | 8   | 3594 | 0.000% | 1.79779  | 1.25  | 0.00 |
| [user] Get Enabled Extensions | 200  | 14  | 10  | 24  | 38  | 67   | 5   | 115  | 0.000% | 1.80727  | 0.34  | 1.43 |
| [user] Get BTC Price          | 200  | 13  | 3   | 4   | 4   | 12   | 2   | 1525 | 0.000% | 1.80755  | 0.42  | 1.43 |
| [user] Create Invoice         | 200  | 98  | 37  | 73  | 103 | 1998 | 20  | 4600 | 0.000% | 1.79099  | 1.60  | 0.00 |
| [user] Pay Invoice            | 200  | 86  | 54  | 113 | 139 | 200  | 27  | 3708 | 0.000% | 1.79090  | 1.61  | 0.00 |
| [user] Search Wallet Payments | 200  | 42  | 16  | 37  | 49  | 148  | 7   | 3592 | 0.000% | 1.79149  | 5.23  | 1.63 |
| [user] Search All Payments    | 200  | 38  | 16  | 30  | 43  | 247  | 7   | 2960 | 0.000% | 1.79150  | 3.96  | 1.50 |
| [user] Logout                 | 10   | 2   | 3   | 4   | 4   | 4    | 2   | 4    | 0.000% | 1.49454  | 0.87  | 0.00 |
| TOTAL                         | 1440 | 54  | 17  | 67  | 103 | 623  | 2   | 4600 | 0.000% | 12.30002 | 14.00 | 5.69 |
