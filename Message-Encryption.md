# Message Encryption

Messages are end-to-end encrypted with AESGCM and a shared key derived using Diffie-Hellman.

## Diffie-Hellman Key Exchange

When sending a message to another user, the Diffie-Hellman key exchange protocol is used to generate private and public key pairs for both the sender and the recipient for each message being sent. This ensures perfect forward secrecy since if the most recent key is exposed, one can be assured that previous messages cannot be decrypted using the same key. 

The public keys are serialized into PEM keys and decoded into UTF-8 strings and exchanged with one another in order to proceed with Diffie-Hellman.

## Message Encryption

Once the sender of the message has received the recipient's public key, the sender can generate a shared key using their own private key along with the recipient's public key. The shared key is derived using HKDF (HMAC-based Extract-and-Expand Key Derivation Function), with the hash function being SHA-256.

The message is then encrypted using the shared key with AESGCM, which provides message encryption alongside message confidentiality and integrity. A single use 16-byte nonce is used for each message and is appended to the cipher.

Because messages are encrypted using a shared key known to both the sender and the recipient, users can plausibly deny having sent a message.

## Message Decryption

Once the recipient has received the cipher, the recipient can generate a shared key using their own private key along with the sender's public key. The shared key is derived using HKDF, with the hash function being SHA-256.

The cipher is then decrypted using the shared key with AESGCM. The nonce is extracted from the key, and the cipher can then be decrypted to the original message.