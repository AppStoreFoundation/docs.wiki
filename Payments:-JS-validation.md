### Validate signature belongs to the signing address

To validate the signature belongs to the signing address, we can use the method recover from [web3.account.recover](https://web3js.readthedocs.io/en/1.0/web3-eth-accounts.html#recover):

```
function checkSignatureMatch(signingAddress, transaction, signature) {
  var expectedSigningAddress = web3.eth.accounts.recover(transaction, signature);
  var isEqual = expectedSigningAddress === signingAddress;
  return isEqual;
}
```