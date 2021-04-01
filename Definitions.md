There are a few basic components to the Yggdrasil Blockchain that represent some of the basic principles of blockchain technology. These components include: the blockchain itself, blocks, transactions, wallets, currency, networking, proof of work, and consensus. Besides these core concepts, there are is an additional component that is present in the blockchain that add some minimal variance from other blockchains: a built-in REST service for interacting with the core network. Detailed descriptions on the different components can be found below.

### The Blockchain

The Blockchain is a basic structure that contains the individual parts making up the core of the technology. This structure is an object containing the following properties: current node identification in the blockchain system, storage of the blockchain to some storage medium, configuration for the number of "hotblocks" to be stored at a time in memory whilst the rest get dumped to a storage medium, a timestamp to note the creation date and time of the current blockchain instance (can be used to calculate uptime), and a list that contains the blocks currently in this blockchain. With that list of properties in mind, it can be noted that this is a very simplistic blockchain. The reason for such a simple design is so that the complexity of consensus and proof of work can be handled by other core components while leaving the methods of storage and working with the blockchain in memory as simple as possible.

### The Block

A collection of the basic components (transactions) of the blockchain is the block. The block is responsible for containing and being the unit used for organisation of ledger data. Blocks are made up of the following properties: a unique index, the time in which the block was created, an object (a list for now) containing transactions, a record of the previous block's hash (this would be used for consensus), the block's own hash, and a nonce value. As the SS Blockchain tech is made better, there will be a transition away from simple lists of blocks and transactions within the chain to the use or trees. This is essential to helping gain consensus.

### The Transaction

The transaction is the most basic component of the SS Blockchain other than the wallet. Transactions contain very limited information and only information about themselves. They are not aware of other transactions (since this is the priority of the Block component). Transactions contain the following properties: a unique index identifier, a creation timestamp, a pointer to the origin of the transaction as well as a pointer to the destination (these pointers would be the public keys of wallets in the blockchain), a variable to hold the amount which is being transferred, a variable containing notes about the transaction (this is usually a string that the origin wallet user fills out), and a hash of the transaction. Between the unique index identifier, timestamp, and transaction hash a transaction can be identified, sorted, and arranged such that consensus is achieved on the blockchain.

### The Wallet

The wallet is essentially a container that holds value on the blockchain. Wallets are defined as a combination of a public and private key pair, with the public key being used as the address to send value to and the private key as the signer for the transaction authorisation. Wallets are only this combination of public and private keys, they do not actually hold a number value. The balance of a wallet is validated by the enumeration of transactions that have been verified and stored in the blockchain ledger. Wallets are interacted with by the use of the REST endpoint server built into the SS Blockchain. The properties of the wallet are: the public key (also known as the address), a unique identifier, the creation date of the wallet, a numerical value for holding the balance (though this value is not considered when sending or receiving currency, it is merely a label so that the wallet doesn't need to query the blockchain every time when someone wants to check their wallet's value), and a hash of the wallet. The private key for the wallet is not stored anywhere in the object or in memory and is immediately destroyed after generation of the public key. When the wallet is created, the private key is shown to the user who made that wallet, but it is up tot the user to store it before it is permanently lost. Eventually, rather than printing the private key to console, it will be written to an encrypted file that has been secured by a password of the user's choice and never written to console.

### Storage

Storage of blockchain data is done in a simplistic method. Each file in the storage is named with the hash of the block and the date in eon seconds appended to it. In order to traverse the chain, blocks (as defined previously) contain the previous block hash, allowing for the indexing and finding of block data. This is a slower approach, but it is an immutable one. The priority of the blockchain here is immutability and accuracy at all costs, even at some performance expense. Every file that represents a block in the chain is a binary object file that can be read into memory and accurately represent a block.

### Mempool

There will need to be some implementation of a mempool for the system. The mempool will contain transactions that are shared between nodes. These transactions are listed in the pending state. Transactions located in the mempool are shared between nodes. Nodes then ingest some transactions at a time to be processed (verified by staking nodes). Some nodes can be setup just to contribute to the mempool. The mempool, to put it simply, is just the equivalent of shared RAM across the network.

### Consensus

The consensus algorithm for this simple blockchain will be proof of stake. The reason for this choice is because proof of stake is a much "greener" algorithm in the sense that it doesn't cause as much energy usage. In the proof of stake algorithm for the blockchain, nodes selected to perform signing of a block will be chosen on a number of factors: number of coins held (this will be related to the reward, such that the reward will be multiplied by a percent factor) and the age of stake (how long has the node staked coins). The combination of these two policies will enable different nodes to be chosen each time. If a bad actor attempts to insert bad data, that actor will lose all stake awards (those awards will be burned by the blockchain itself). A stake must be a minimum of 50 minted coins.

### Fees

Fees that are built into the system will be a very small percent and will not be paid to the validators. Fees are burned, thus keeping the generation of new currency under control. This is open to be changed, since there is going to be a-lot of testing and experimentation before this is implemented.

### Reward

Rewards are paid to validators. Rewards will be an agreed percentage of the amount staked. This percentage will start high and decrease by half until equal to the fees to send to other users. The halving of these rewards will occur every two years. The concept of diminishing return from reward for work versus the burning fee and their balance in limiting circulating supply will need to be solved. There could be the potential for scaling burn fee and award depending on some influential factors such as speedier transaction handling or other undiscovered factors.

### Networking

Networking for the chain will be a P2P network, with some security layer. How this will be achieved is something requiring further discussion, but hopefully this can be accomplished with end-to-end encryption between nodes, so that the data is verifiable and unfudgeable. These encrypted connections should also help keep the supporters of the blockchain safer from bad actors.