WIP

# TLS

How it works with TLS

# Network Code

The server and clients communicate with each other using TCP over TLS-secured sockets. Application messages are split into a header and a payload.

## Header

The message header is a list of `key: value` tuples delimited by newline characters (`\n`). The message header is the control information that tells the client or server how to handle the data that it has received from the socket.

The end of the message header is denoted by two subsequent newline characters: `\n\n`. Everything afterwards is considered the message payload (optional).

## Payload

The message payload is everything in the application message after the end of the headers, which is denoted by `\n\n`. The payload is optional, and control messages generally do not contain payloads. Typically, only user-to-user messages contain a message payload. The payload can either be an encrypted message that one user sends to another user, or a public key that is being shared for Diffie-Hellman ([see Message Encryption](Message-Encryption)).

### Supported Formats

[Please refer to Message Encryption for more details on how messages are end-to-end encrypted](Message-Encryption).

#### Text

Text messaging is supported by simply appending the plaintext to the application message. However, messages between users are end-to-end encrypted, so the plaintext is first encrypted. The ciphertext is then encoded into Base64 and then decoded into a UTF-8 string, which allows it to be appended to the plaintext header.

Text messages are indicated by the `type: text` header. This tells the recipient client how to decode the string back for display.

#### Images

Images must first be encoded into Base64 and then decoded into a UTF-8 string. This string proceeds to be treated as a text message like above, where it must be encrypted and go through another round of encoding and decoding to allow it to be appended to a plaintext header.

Image messages are indicated by the `type: image` header. This tells the recipient client how to decode the string back for display. As an image, it must go through another round of decoding and encoding to be converted back into bytes. The bytes are loaded directly into memory when displayed to avoid needing to save the image on the disk.
