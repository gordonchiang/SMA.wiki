## Installation and Usage

**[Please refer to the README.md for instructions on how to run Secure Messaging Application](https://gitlab.csc.uvic.ca/courses/2021091/SENG360/teams/group-16/sma)**.

**Please refer to the [archived legacy Gitlab repo](https://gitlab.csc.uvic.ca/courses/2021091/SENG360/teams/group-16/sm-legacy) to view the project's activity history**. Secure Messaging Application moved repos because of a bug that prevented us from pushing changes to the legacy repo. The legacy repo was cloned to this repo--this repo is now the most up-to-date.

[A video demo of Secure Messaging Application in action can be found here](https://gitlab.csc.uvic.ca/courses/2021091/SENG360/teams/group-16/sma/-/blob/main/doc/Demo_Video.mp4).

## Documentation

See the below implementation notes for detailed technical specifications and explanations for how each requirement is implemented.
| Requirements | Result | Implementation Notes |
|--------------|--------|----------------------|
| SM must support 1:1 messaging ~~and may support group chats (that’s optional)~~ | 1:1 messaging supported | [Application Networking](Application-Networking) |
| Text messages as well as pictures should be supported | Integrated GUI for displaying text and image messages | [Application Networking](Application-Networking) |
| Message history is kept in encrypted form (at-rest encryption) | Message history is encrypted and stored locally | [Message History](Message-History) |
| Message history (for a particular conversation) can be deleted by a user | Users can delete their locally stored message history | [Message History](Message-History) |
| Message transport uses end-to-end encryption with perfect forward secrecy | Messages are end-to-end encrypted with AESGCM and a shared key derived using Diffie-Hellman | [Message Encryption](Message-Encryption) |
| Users are authenticated (i.e., they should be guaranteed to talk to the right person) | Clients connect via TLS to the server and server authenticates client with user credentials (username and password) | [Application Networking](Application-Networking) and [Account Management](Account-Management) |
| Message integrity must be assured | Messages are encrypted with AESGCM which provides built-in message integrity checking | [Message Encryption](Message-Encryption) |
| Users can plausibly deny having sent a message | Messages are encrypted with AESGCM using a shared key which is known to both users allowing either to plausibly deny sending the message | [Message Encryption](Message-Encryption) |
| Users can sign up for an account and also delete their account | Users can register a new account or delete an existing account with a username and password | [Account Management](Account-Management) |
| SM must be implemented in Python | Secure Messaging Application is implemented in Python | [See README.md and source code](https://gitlab.csc.uvic.ca/courses/2021091/SENG360/teams/group-16/sma) |

High level DFD: ![Data Flow Diagram of the Application](https://gitlab.csc.uvic.ca/courses/2021091/SENG360/teams/group-16/sma/-/blob/main/doc/DFD_visual.png)