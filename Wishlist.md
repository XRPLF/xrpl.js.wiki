# 1.x.x

- [ ] Add `LastLedgerSequence` as alias for `maxLedgerVersion`
- [ ] Deprecate `maxLedgerVersion`
- [ ] Convert tests to TypeScript
- [ ] Add true integration tests
- [ ] Handle all TODOs
- [ ] [TypeDoc](http://typedoc.org/) documentation ([example](https://machinomy.com/documentation/api/classes/_index_.machinomy.html))
- [ ] Better support for amendments
- [ ] Reduce dependencies
- [ ] Expose the methods needed to calculate Check IDs "offline"
- [ ] Update the `RippleAPI Beginners Guide`

# 2.0.0

- [ ] Combine `getAccountInfo` and `getSettings`
- [ ] Remove deprecated fields
  - [ ] In `Ledger` type: `seqNum`, `totalCoins`, et al.
- [ ] Rename `counterparty` back to `issuer` (?)
- [ ] Remove `maxLedgerVersion`

# Done

- [x] Finalize `request()` and avoid validating parameters (validation is performed by rippled)
- [x] Specify amounts in drops (0.000001 XRP), like the `rippled` API (Machinomy works with Ether similarly, specifying amounts in `Wei` and using `web3`'s `toWei` function)
- [x] Increase parity with rippled (see Google doc)