**WIP**

User accounts and credentials are saved on the server in `users.db`. Users may register new accounts, login to an existing account (authentication), and delete an account. 

# User Credentials Database

User credentials are saved to the `users.db` which is automatically created by the server upon initialization if it does not exist.

`users.db` contains the `users` table:

| username | password_hash | salt |
| ------ | ------ | ------ |
| text | blob | blob |

# Account Registration

Users can register a new account with the server by selecting the `Register` option in the login menu. The user will then be prompted for a username and password, which undergoes input validation before being sent to the server.

If the username is unique, then the username, hashed password, and a randomly generated 16 byte salt is stored in the `users` table.

## Input Validation

\n, ., /, etc.

## Password Storage

kdf

# Account Deletion

# User Authentication (Login)

Users can attempt to authenticate themselves to the server by selecting the `Login` option in the login menu. The user will then be prompted for a username and password which is sent to the server. The server attempts to match the inputted username with a record in the `users` table. If successful, the inputted password is verified by hashing it with the stored salt and matching it with the stored hashed password. If verification is successful, the server notifies the client of successful authentication with the following headers ([see Application Networking](Application-Networking)): `event: login` and `status: success`. If any step is unsuccessful, a `status: failure` header is returned to the client instead, and the client must attempt to re-authenticate.
