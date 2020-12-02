## State

- State
  - denom: String
  - owner: CanonicalAddr
  - poll_count: u64
  - staked_tokens: Uint128

- TokenManager
  - token_balance: Uint128
  - locked_tokens: Vec<(u64, Uint128)>
  - locked_nfts: Vec<(u64, String)>
  - participated_bid: Vec<u64>

- bidder
  - denom: String
  - token_id: String
  - price: Uint128

- BidStatus(enum)
  - InProgress
  - Tally
  - Passed
  - Rejected

- Bid
  - creator: CanonicalAddr
  - status: BidStatus
  - highest_bid: Uint128
  - minimum_bid : Uint128
  - bidders: Vec<CanonicalAddr>
  - bidder_info: Vec<Voter>
  - end_height: u64
  - start_height: Option<u64>
  - description: String

## Msg

- BitNft 
  - list_id: u64
  - denom: String
  - token_id: String
  - price: Uint128

- WithdrawTokens
  - amount: Option<Uint128>

- ListNft
  - description: String
  - start_height: Option<u64>
  - end_height: Option<u64>
  - start_price: Uint128

- EndList
  - list_id: u64

## Methods

### public
- init
- handle
- query
- stake_token
- withdraw_token
- list_nft
- bid_nft
- end_bid

### private
- send_token
- send_nft
- get_nft
  - denom: String
  - id: String


