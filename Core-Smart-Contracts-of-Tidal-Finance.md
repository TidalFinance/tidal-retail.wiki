# Seller

[0xc73c6c3e80c28dbc55f65bbdc895e828bb98c72d](https://polygonscan.com/address/0xc73c6c3e80c28dbc55f65bbdc895e828bb98c72d)

Seller is the smart contract where sellers of the insurance provide USDC to the pool and earn USDC and TIDAL.

The core functions are:

1. To deposit USDC to the pool (balance will be effective next week)
`function deposit(uint8 category_, uint256 amount_) external lock`

2. To reduce USDC to the pool (receives refund immediately)
`function reduceDeposit(uint8 category_, uint256 amount_) external lock`

3. To withdraw USDC from the pool (fund will arrive in 1 - 2 weeks)
`function withdraw(uint8 category_, uint256 amount_) external`

4. To change basket of covered assets.
`function changeBasket(uint8 category_, uint16[] calldata basketIndexes_) external`

5. To collect earned premium of USDC.
`function claimPremium() external lock`

6. To collect earned bonus of TIDAL.
`function claimBonus() external lock`

Please node that currently category_ should always equals to 0, as we only have one category.

