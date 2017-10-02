There are four key components that the Mercury Protocol is comprised of. Any application that integrates with the protocol can take advantage of any of these components within their own application for their own application-specific use cases.

1. <a href="#Identity">Identity</a>
2. <a href="#Content">Content</a>
3. <a href="#Reputation">Reputation</a>
4. <a href="#Rewards">Rewards</a>

<a name="Identity" />

# Identity

Every user on the protocol maintains a single identity, but multiple addresses by following the [BIP-0032](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) Hierarchical deterministic (HD) wallet standard (adopted for Ethereum). 

### Why not just use standard wallets?

Traditional wallets can hold a bunch of keypairs, each with some cryptocurrency attached to them. However, there's a few limitations to managing these wallets:

* Not intended to be shared and used on several systems simultaneously
* Requires user to back up wallet every time a new keypair is generated
* While these wallets allow you to hide private keys by using the wallet encrypt feature and not sharing the password, these "neutered" wallets lose the power to generate new public keys on-demand

Overall, managing multiple wallets is too complex.


### How does a BIP-0032 wallet help?

- **Easy Backups of Unlimited Accounts**
    - Hierarchical deterministic (HD) wallets allow you to create a large number of keys (keypairs) that all derive from a single parent master key. This means that if you control the master parent key, you can generate the entire tree of child keys. So instead of needing to make repeated backups of your wallet, you can create a single backup when you create the wallet, and then you are never required to make a new backup because you can just recreate ALL of the child keys from the parent key. 
    - In this regard, a [BIP-0032](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) wallet will allow us to generate new addresses for a user on-demand, but without the need to continuously backup addresses/keys. The magic is that each derivative address/key is not random, but rather a derivative of the first one (also known as the seed). The third is derived from the second, the fourth from the third, and so on. 

![](https://github.com/bitcoin/bips/raw/master/bip-0032/derivation.png)

- **Secure**
    - Wallets use a cryptographically secure mechanism, namely elliptic curve cryptography using the field and curve parameters defined by secp256k1, that doesn't allow anyone to guess any of the private keys in the wallet without knowing the seed.
    - Able to securely derive the entire tree of public keys from a parent public key without needing any private keys. This allows us to implement features where the user can choose to make ONLY their public keys available to certain applications, which would allow that application use that public key to generate a receiving address for transactions occurring on the protocol, but not be able to generate any new spending transactions on behalf of the user.

- **Per-application balances**
    - Able to create specific branches of keypairs for each application on the protocol. Then each application can only receive the private key at the top of their branch, allowing them only access to coins in that branch. This would, for example, allow us to enable features where a user can choose to create a wallet for a single application on the protocol, and only allocate a certain amount of coins to that application. 

- **Easy accounting and visibility**
    - If an application wants give read-only permission of transactions occurring in its application to another application, they can simply give the application the public key at any level in the tree, and the other application will be able to view transactions below that key in the tree, but won't be able to spend any of the coins.

We feel such features are an important for users and platforms on the Mercury Protocol.

### Who stores the private key of the user?

The private key is owned and maintained by the user. It is never stored with any single application on the protocol.

We will be following the [BIP-0039](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) pneumonic approach, which involves generating a mnemonic code or mnemonic sentence (a group of easy to remember words) for the generation of hierarchical deterministic wallets. In short, how this works is that a PBKDF2 function is used to covert the pneumonic into a binary seed. This seed can be later used to generate deterministic wallets using BIP-0032 or similar methods.

The user simply has to remember this pneumonic to retrieve their hierarchical deterministic wallets. The user can choose to store it offline or online, wherever they feel is safest. We will provide users with recommended best practices for storing their pneumonic seed.

### Will all the applications on Mercury Protocol use the same wallet?
Hierarchical deterministic wallets allow for multiple accounts to associated with the master parent account. Every user on the Mercury Protocol will have a single HD wallet seed, and every application will be able to maintain a specific wallet derived from the seed wallet. This gives every application control over their own derived wallet for each user. 

We will provide mechanisms for applications to then derive additional keys off their derived key, which is useful when, for example, the application wants users to have multiple wallets. 

Additionally, the protocol will provide a seamless smart contract API that makes it simple for any derived wallet to communicate with another derived wallet, allowing any application that is integrated onto the protocol to seamlessly transact with users across applications in order to enable cross-application services.

<a name="Content" />

# Ownerless Content

One of the primary goals with the Mercury Protocol is to enable a platform where content is decentralized and owned by the user, and not any single controlling party. **We plan to provide an easy to use smart contract "API" that makes it simple and safe to store and retrieve user generated content that is privately and securely stored by the protocol, from any Mercury-protocol integrated application.**

Some of this data may reside on the blockchain, and some may reside off the blockchain in some decentralized storage solution, such [IPFS](https://ipfs.io/) or [Swarm](http://swarm-gateways.net/bzz:/theswarm.eth/). 

Users can choose to store certain sensitive data (e.g. date of birth, earnings, etc.) privately within the protocol. There's various ways we can implement this, and the exact mechanism is still being reviewed. Some things we are looking into zero-knowledge proofs such as [zkSNARKs](https://blog.ethereum.org/2016/12/05/zksnarks-in-a-nutshell/), storing it offline via [Oracalize](http://www.oraclize.it/), or using [multiparty computation protocols](https://en.wikipedia.org/wiki/Secure_multi-party_computation) such that contracts can contain private information.

Other types of data, such as content, media or messages, will be stored publicly. However, all such data will be stored pseudonymously (i.e. associated with an Ethereum address) and not tied to the user's name or identity.

![ownerless content](http://res.cloudinary.com/preethi-kasireddy/image/upload/v1504549667/Screen_Shot_2017-09-04_at_11.27.18_AM_bmztlg.png)

<a name="Repuation" />

# Reputation

A rampant issue among most communications platforms today is harassment and trolling. As a result, we are very focused on fixing that by providing a reputation system that is _built into_ the Mercury Protocol. 

Every user will have a central "Reputation" metric that measures their collective reputation across every application they are a part of. Each application that integrates the protocol can choose to set the parameters for how various behaviors in their application affect this global score. 

The scoring system will be explained further in our technical whitepaper coming out soon.

The possibilities are endless for the types of behaviors that could gain or lose reputation points. The purpose of such a system is to create a global and publicly verifiable reputation for every user that incentivizes them to demonstrate positive behavior over time. Applications can then choose to use a user's reputation for various things, such as the cost of services, access to services, access to content, or anything, really.

**We believe that by making users pay operational costs for negative behavior, it puts a greater emphasis on quality content to maintain a healthy and sustainable ecosystem.**

![Reward vs Punishment](http://res.cloudinary.com/preethi-kasireddy/image/upload/v1504462439/Screen_Shot_2017-09-03_at_11.13.40_AM_iotuo0.png)

<a name="Rewards" />

# Rewards

Users are the bread-and-butter of every communications and social media platform: by generating, promoting and interacting with content in ways that other users find useful, they add value to other users and the underlying platform. However, current applications don't reward users for their time, attention and contributions. Instead, they suck their attention with useless content, scrolls, and clicks that are driven by advertisers and marketers.

We plan to change that by using the Global Messaging Token (GMT). GMT is a token that can be used as a utility metric for communication platform participation. Instead of collecting user data in exchange for providing a service, applications that use the Mercury Protocol can provide services that cost Global Messaging Tokens (GMT). 
 

The token is completely run on the Ethereum blockchain, and creates a incentive system that gives more power to the end user. Specifically, if a user generates content of value (as determined by any given platform), they could be awarded tokens that can be exchanged for various other features or services within the platform. Moreover, when a user wants to use a service, they give some amount of GMT to the application. Some tokens are given to application developers, but most are directed to the User Growth Pool to reward active users. The recipient then gets a small amount of tokens for their time and attention. Most importantly, when users participate in the platform, they are actually awarded tokens from the user growth pool.

![reward system](http://res.cloudinary.com/preethi-kasireddy/image/upload/v1504549899/Screen_Shot_2017-09-04_at_11.31.22_AM_g8hois.png)

### How any application can use the reward system
The Mercury Protocol will provides a set of smart contract "APIs" that make it easy to seamlessly integrate GMT and the underlying reward mechanism into their application. Then any application that integrates the protocol can choose what application-specific actions and contributions users should be rewarded for, and what premium interactions they can pay for, and for how much, using the defined schema provided by the protocol.

For example, you may choose to integrate GMT reward smart contracts to allow users to send micro-tips to other users for things like:
  - Producing interesting content
  - Helping promote an article 
  - Saying something funny or useful (e.g. in the comments)
  - ..etc.

And you might choose to offer premium services that users can pay GMT for, such as:
  - Send a paid message to a high-profile user or celebrity
  - Send a premium message type (e.g. special emojis or cards)
  - Be featured in a Featured section of the application
  - ...etc.