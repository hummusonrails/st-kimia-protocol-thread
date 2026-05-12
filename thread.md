# Kimia Protocol X thread submission

Bounty: Write a Twitter Thread on Kimia Protocol  
Listing: https://superteam.fun/earn/listing/write-a-twitter-thread-on-kimia-protocol/  
Required tag: @KimiaProtocol

## Thread

1/ Perp funding is one of crypto’s weirdest yield sources.

When traders pay to stay leveraged, someone on the other side collects that funding.

Usually that “someone” is a market maker, desk, or deeply online DeFi person with tooling.

@KimiaProtocol wants to make it a normal Solana product.

2/ The simple version:

Kimia turns perp funding into fixed income.

Deposit USDC, the protocol runs a delta-neutral position behind the scenes, then tokenizes the position so users can choose what they actually want:

fixed yield, floating yield, or tradable exposure.

3/ The stack is more interesting than “yield vault with a website.”

Kimia is built as separate Solana Anchor programs:

- on-chain SOL perps
- delta-neutral vault
- PT/YT split engine
- yield AMM
- intent router
- kUSD stablecoin layer

That modularity is the point.

4/ PT/YT is the mental model that clicked for me.

PT = principal token. It redeems 1:1 at maturity.

YT = yield token. It gets the yield earned until maturity.

If PT trades at a discount, buying it locks a fixed rate. If you buy YT, you’re making a funding-rate bet.

5/ The AMM is purpose-built for fixed rates.

A normal x*y=k pool is wrong because PT should converge to par as maturity approaches.

Kimia uses a yield-space curve where time is part of the invariant, so PT pricing decays toward 1:1 instead of pretending time does not exist.

6/ Why Solana?

This design wants cheap, fast, composable transactions. Funding updates, liquidations, vault rebalancing, splits, AMM swaps, and intent verification all need to happen without turning UX into a gas-fee crime scene.

That is a very Solana-shaped problem.

7/ Is the problem noble?

Yes, mostly.

Fixed income is boring in the best possible way. Crypto has plenty of 500% APY slot machines. It has far fewer products where the user can say, “I want this rate, over this period, with this risk,” and actually verify the path on-chain.

8/ The roast: Kimia is still mentally expensive.

Perps + hedging + PT/YT + yield AMM + intents is a lot for normal users.

The win condition is not just shipping the primitives. It is making the app explain, in plain language, “you are taking these risks to earn this kind of yield.”

9/ What I’d want as a user:

- a fixed-rate quote with worst-case assumptions
- a clear “where does yield come from?” screen
- visual risk labels for funding, oracle, liquidity, and smart contract risk
- a simulator for PT vs YT outcomes before I touch real USDC

10/ If Kimia gets the UX right, Solana gets something useful: a native fixed-income layer built from on-chain perps instead of opaque off-chain yield.

That could matter for DAOs, treasuries, structured products, and users who want yield without pretending every deposit is risk-free.

Follow @KimiaProtocol if you’re watching Solana DeFi move past simple spot swaps.
