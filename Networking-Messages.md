Networking messages are based on the bitcoin implementation. There will be analysis for improvements to this network's implementation, but generally...why reinvent the wheel if the wheel works as specified?

References:

[https://developer.bitcoin.org/reference/p2p_networking.html](https://developer.bitcoin.org/reference/p2p_networking.html#getdata)

## Message Structure

Messages sent between nodes consist of the header and an optional body, with the body being either a section of blocks for the blockchain (though in this message, the message only contains block headers and not the blocks themselves, those would need to be queried separately), block messages (the payload would contain up to a X number of transactions at a time, there is a potential for a partial block message), and transactions (each transaction message contains only one message at a time).

## Message Headers

Message headers are included for every message that is sent between nodes. Message headers contain all the necessary information for working with the payload. A message header consists of the following properties:

- network: char[]
    - Bytes that indicate the network which the message is part of (MAIN, TEST)
- request: char[]
    - The type of request being made (getBlock, getBlockchain, blockData, blockchainData, getTransaction, transactionData).
- payloadSize: uint64
    - The size of the payload being sent or received in the message. Payload has a max of 64 MB. Messages with a larger payload size will be ignored or rejected.
- checkSum
    - The first eight bytes of SHA256(SHA256(payload)). Added for security.

# Blockchain Data Messages

## getData Message Payload

Get block messages provide a mechanism for nodes to retrieve specific blocks from other nodes.   A getBlock message will be responded with a block response message. A getBlock message can contain more than one block header hash: allowing for more than one block to be requested. A getBlock message contains the follow properties:

- version: int
    - Version of the protocol that the message conforms to.
- type: char[8]
    - The type of getData request: (BLKC, BLKS, TXNS, MMPL)
- hashCount: int
- objectHeaderHashes: char[32]
- stopHash: char[32]

## Data Response Message Payloads

Data response messages contain payloads that can be either: block headers, block contents (transaction headers), transaction contents, or not found messages.

### Header Response

Header response messages contain only metadata about blockchain objects, whether those objects be blocks or transactions.

1. Header Message
    - headerCount: int
    - type: char[8]
        - Type determines which header type is being returned (BLK or TXN).
    - previousHash
    - hash
    - nonce
    - transactionCount: int

### Transaction Content Response Messages

Transaction content response messages contain the data of a transaction and are made up of the following properties (you may notice that it resembles the transaction object, thats because it is one and the same):

- index
- timestamp
- originAddress
- destinationAddress
- amount
- note
- transactionHash
- beloningBlockHash

# Control Data Messages

## Address Message Payload

Address messages are used for transferring IP addresses amongst nodes so that the distributed network can gain knowledge about other nodes in the network. IP Address messages are communicated in bulk. The address message payload contains the following properties:

- ipAddressCount: int
- ipAddresses[]

Contained within the ipAddresses array, there is the following payload for each ipAddress:

- time: int32
- services: int64
- ipAddress: char[16]
    - IP Addresses in IPv6 format.
- port: int16

## Ping Pong Message Payloads

Ping pong messages are used for ensuring the nodes that are connected to are still alive. If a node does not respond to a ping message with a pong message, then the connection is closed. A ping and a pong message are identical, with the pong message containing the same nonce as the ping message in response. Ping and pong messages only contain one property: nonce.

## Handshake Message

Handshake messages verify that the connection between nodes attempting to send messages is ready for conversing. These messages contain the necessary data for identifying the participating nodes, the version of the protocol that either node understands, and the services that are able to be served by either node. A handshake message contains the following properties:

- version
- services
- timestamp
- addressReceiver
    - IPv6 address of the receiving node that is perceived by the transmitting node.
- portReceiver
    - Port of the receiving node that is perceived by the transmitting node.
- addressSender
    - IPv6 address of the transmitting node that is perceived by the receiving node.
- portSender
    - Port of the transmitting node that is perceived by the receiving node.
- nonce
- relayType
    - describes the type of relay the transmitting node desires to have. This is used to describe say, a client wallet node instead of a full node.