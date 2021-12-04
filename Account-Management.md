User accounts and credentials are saved on the server in `users.db`. Users may register new accounts, login to an existing account (authentication), and delete an account. User credentials are transmitted from client to server over TCP through a TLS-secure socket ([see Application Networking](Application-Networking))

# User Credentials Database

User credentials are saved to the `users.db` which is automatically created by the server upon initialization if it does not exist.

`users.db` contains the `users` table:
| username | password_hash | salt |
|----------|---------------|------|
| text | blob | blob |

# Account Registration

Users can register a new account with the server by selecting the `Register` option in the login menu. The user will then be prompted for a username and password, which undergoes input validation before being sent to the server.

If the username is unique, then the username, hashed password, and a randomly generated 16 byte salt is stored in the `users` table.

## Input Validation

User input undergoes simple input validation client-side before being sent to the server.

Username inputs are validated to be alphanumeric only.

Password inputs are validated to not contain forbidden characters (newline `\n` characters that could interfere with application message parsing), have a minimum length of 8 characters, and not match a password in a list of common passwords.

The same input validation steps are performed server-side.

## Password Storage

User passwords are salted and hashed server-side using [Scrypt](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/?highlight=PBKDF2#scrypt), a key derivation function which is recommended for password storage. Scrypt is configured with a derived key length of 32 bytes, a CPU/memory cost of 2\*\*14 (recommended minimum for interactive logins), a block size of 8, and a parallelization of 1. A 16-byte random salt is also used to generate the key derivation function.

A hashed password is derived from the key derivation function using the user's plaintext password and a randomly generated salt as input. The resulting hashed password and salt are stored in the `users` table.

# User Authentication (Login)

Users can attempt to authenticate themselves to the server by selecting the `Login` option in the login menu. The user will then be prompted for a username and password which is sent to the server. The server attempts to match the inputted username with a record in the `users` table. If successful, the inputted password is verified by hashing it with the stored salt and matching it with the stored hashed password. If verification is successful, the server notifies the client of successful authentication with the following headers ([see Application Networking](Application-Networking)): `event: login` and `status: success`. If any step is unsuccessful, a `status: failure` header is returned to the client instead, and the client must attempt to re-authenticate.

# Account Deletion

Authenticated users can delete their account from the sever by selecting the `Delete Account` option in the main menu. The user is prompted for a username and password which is sent to the server. The user must also confirm their desire to delete their account, as this action is irreversible. The username and password are sent to the server to re-authenticate the user (see User Authentication (Login) above). If successful, the according record in the `users` table is deleted, and the user's locally saved data is also deleted: `event: delete` and `status: success`. If unsuccessful, a `status: failure` is returned to the user instead, and the user can re-attempt to delete their account by re-authenticating.
