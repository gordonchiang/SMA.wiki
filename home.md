WIP

| Requirements | Implementation Notes |
| ------ | ------ |
| SM must support 1:1 messaging and may support group chats (that’s optional) | cell |
| Text messages as well as pictures should be supported | cell |
| Message history is kept in encrypted form (at-rest encryption) | [Message History](Message-History) |
| Message history (for a particular conversation) can be deleted by a user | [Message History](Message-History) |
| Message transport uses end-to-end encryption with perfect forward secrecy | [Message Encryption](Message-Encryption) |
| Users are authenticated (i.e.,they should be guaranteed to talk to the right person)  | cell |
| Message integrity must be assured | [Message Encryption](Message-Encryption) |
| Users can plausibly deny having sent a message | [Message Encryption](Message-Encryption) |
| Users can sign up for an account and also delete their account | [Account Management](Account-Management) |
| SM must be implemented in Python | cell |