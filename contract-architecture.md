## State

- State
  - denom: String
  - owner: CanonicalAddr
  - poll_count: u64
  - pub staked_tokens: Uint128

- TokenManager
  - token_balance: Uint128
  - locked_tokens: Vec<(u64, Uint128)>
  - participated_polls: Vec<u64>

- Voter
  - vote: String
  - weight: Uint128

- PollStatus
  - InProgress
  - Tally
  - Passed
  - Rejected

## Msg

- BitNft 
  - poll_id: u64
  - vote: String
  - weight: Uint128

- StakeVotingTokens

- WithdrawVotingTokens
  - amount: Option<Uint128>

- CreatePoll 
  - quorum_percentage: Option<u8>
  - description: String
  - start_height: Option<u64>
  - end_height: Option<u64>

- EndPoll
  - poll_id: u64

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


