# Introduction
- The internet has created more opportunities for creators to earn a living than ever before
- The online creator industry has grown to over a $100B industry
- It is largely dominated by a few large aggregator platforms that control a majority of the "demand" consumers
- Although they profit off the creators work, the "supply", the creators have almost no power in this economy since their connection to an audience and ability to monetize an audience are all controlled by the platforms
- We are proposing a new decentralized protocol for representing the relationship between creators and fans in a way that does not lock them into any platforms, and does not require any third parties sitting between them

# Problem: Creator Lock-in
- Platforms are the true owners of the creators' audiences which allows them to exercise two powers over their creators: 1) Lock In: switching to a new platform means building their audience from scratch 2) Deplatforming: Platforms can remove creators without notice or reason, removing their access to audience and monetization over night
- This allows platforms to exercise monopolistic control over creators which manifests three major problems for creators: 

1. _Unpredictable Take Rates_: Platforms charge a take rate or fee on earnings that creators generate. Since creators are locked in and can't leave the platform, they are subject to whatever fees the platform wants to charge
2. _Control of Content (Direct):_ Although creators are technically providing content to their audience, since it is hosted by the platforms. This means they have the power to remove content or pieces of content, changing or blocking the messages that creators are communicating.   
3. _Control of Content (Indirect):_ Since creators are reliant on platforms for their income, they are strongly incentivized to produce content that aligns with the platforms views to avoid risking getting kicked off. Since the world is receiving its information primarily through online media now, this means that the few platforms control most of the worlds information. That's scary.


# The Portable on Chain Fanbase: Audience Protocol
- Audience Protocol leverages the unique properties of blockchain technology to model the Creator <> Audience relationship in a manner that is naturally resistant to the power exercised by platforms: 
1. Lock In Prevention: Creators should be the owners of their audience, if they would like to host their content on another platform, or build their own, they should be able to take their audience with them
2. Un-Deplatformable: The only parties that should be able to make decisions about the Creator <> Audience relationship are the Creators and individual audience members

- Principle: Move all aspects of audience management and monetization to on chain
    - This means that all interaction between creators and their fans are only controlled by those two parties. There are never intermediaries
- The protocol: 
1. Creators can create "Support Levels". These are configuration objects that live on chain so they can only be removed when a creator decides to stop paying the rent for them (equivalent of deleting them). "Support Levels" are simply Accounts that contain a few pieces of data: a Name, a Price, an Expiration Period, a Claim, and a Description of what the "Support Level" provides to a fan. 
2. Fans can pay into a Creators "Support Level" by paying the Price listed on it. When they do this they will receive an on chain "Receipt" for doing so. As part of that payment, fans will pay the rent exemption fee to keep that receipt as long as needed. Only they can remove that rent fee which is the equivalent of withdrawing their support. 
3. Creators can query the Receipts for each of their support levels, this is how they access their audience

# Creator Ecosystem on top of Audience
By having the core interaction between creators and their audience live soley on chain through the audience protocol where they are guaranteed to be preserved, we can leverage those guarantees to build an ecosystem of hyrbid web2/web3 creator platforms that more equitably empower the creators that make them possible. Some of these include: 

- Decentralized Patreon
- Identity/access management based on Audience
- Decentralized blogging and newsletters
- Building the next youtube, spotify etc on Audience

