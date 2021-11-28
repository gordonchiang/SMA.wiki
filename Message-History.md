
Message History uses a hybrid cryptosystem of AESGCM and RSA.

Originally, message history was encrypted with only RSA; however, the maximum length of data that could be encrypted with RSA was only 190 bytes.



The private and public RSA keys are saved to the logged in user's config.json file. The private RSA key requires the user's password.

AESGCM is used to encrypt every message that is to be saved in the history. In turn, the AESGCM keys and nonces are encrypted with the public RSA key and concatenated in front of the encrypted message to create entries in the history. This is done automatically by the client software when sending and receiving messages.

In order to decrypt the history, the user must select a conversation with a peer to read and input their password. If the password is valid, then the client software uses the private RSA key to decrypt the AESGCM key and nonce. Then, the AESGCM key and nonce are used to decrypt the message in the history. This is repeated for every message in the history.

Finally, the plaintext history is displayed in the GUI. 