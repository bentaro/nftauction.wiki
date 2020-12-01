## State

- State
  - denom: String
  - owner: CanonicalAddr
  - poll_count: u64
  - staked_tokens: Uint128

- TokenManager
  - token_balance: Uint128
  - locked_tokens: Vec<(u64, Uint128)>
  - participated_bid: Vec<u64>

- bidder
  - denom: String
  - token_id: String
  - price: Uint128

- PollStatus(enum)
  - InProgress
  - Tally
  - Passed
  - Rejected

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


