This guide will walk you through the basics of interacting with Bitmark blockchain via the SDK.

## Create an account
Within the Bitmark system, an account represents any entity capable of creating and owning property, whether individuals, institutions, or organizations. To create an account:

```swift
let account = try Account()
```

New accounts will be created in `testnet` by default, so the related operations will be recorded in an alternative Bitmark blockchain which is designed for testing. To create an account in the actual chain, switch `network` to `livenet`:

```swift
let account = try Account(network: .livenet)
```

Here we create two accounts for Alice and Bob for the usage examples:

```swift
let alice = try Account()
let bob = try Account()
```

## Create an asset
An asset in the Bitmark system is composed of the record registered in the Bitmark blockchain and the actual file content on the internet, which is also hosted by Bitmark Inc.

<p align="center">
  <img width="640" src="https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/Digital%20Asset%20(1).png">
</p>

### asset record
The record describes the open information related to an asset: `name` and `metadata`. Each asset record can be uniquely identified by the asset ID, which is derived from the fingerprint of the file by [SHA3-512 hash](https://en.wikipedia.org/wiki/SHA-3). As a means for avoiding data duplication and thereby minimizing blockchain size, **an asset can only be registered once in the Bitmark blockchain**. The account who successfully registers an asset in the blockchain is called as `registrant`.

To create an asset:
```swift
var asset = Asset() // we will mutating set value later, so it requires var
try asset.set(name: "Bitmark SDK tutorial")
try asset.set(metadata: ["author": "Bitmark SDK developers",
                             "date": "2017-11-15"])

// load the asset file from specified path and assign the accessibility
asset.loadFromFilePath('readme.txt', 'public').then(...);
```

## Issue bitmarks

### asset file
The registrant can determine the accessibility of an asset, either `public` or `private`. The following table describes the differences.

| accessibility | encryption | access right                             |
|---------------|------------|------------------------------------------|
| public        | YES        | every one                                |
| private       | NO         | the issuer and the current bitmark owner |

For Alice to issue bitmarks for an asset with file, specify the **asset file** and **quantity**, i.e., the number of bitmarks:

```swift
let (issues, assets) = try alice.issueBitmarks(assetFile: fileURL,
                                           accessibility: .privateAsset,
                                            propertyName: "Bitmark SDK developers",
                                        propertyMetadata: ["author": "Bitmark SDK developers"],
                                                quantity: 3)
```

The one who issues bitmarks is called as `issuer`, also the first owner of a bitmark. The issuer can issue multiple bitmarks for the same asset, thereby creating different properties from the same digital object, which could be seen like limited editions. In this example, there are at most 3 different people who can own the property right to the asset, but currently they all belong to Alice.

<p align="center">
  <img width="640" src="https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/Issue%20Bitmark%20(1).png">
</p>


## Transfer a bitmark

To transfer the bitmark, specify **bitmark ID** and **receiver's account**.

```swift
let bitmarkid = issues.first!.txId!
try alice.transferBitmark(bitmarkId: bitmarkid, toAccount: bob.accountNumber.string)
```

After the transfer transaction is confirmed, the current owner of the first bitmark becomes Bob.

<p align="center">
  <img width="640" src="https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/Transfer%20Bitmark%20(1).png">
</p>


## Download an asset file

Use **bitmark ID** to download an asset file.

```swift
let (filename, data) = try bob.downloadAsset(bitmarkId: bitmarkId)
```

## Transfer with 2 signatures
Similar to normal transfer, transfer with 2 signatures requires both sender and receiver to sign for the transaction. Suppose that Alice want to transfer a bitmark to Bob with 2 signatures transfer.

First, Alice needs to create a transfer offer to Bob's bitmark account.
```swift
let offferID = try alice.createAndSubmitTransferOffer(bitmarkId: bitmarkId, recipient: bob.accountNumber.string)
```

And then, Bob needs to sign for the transfer offer to receive the bitmark
```swift
try bob.signForTransferOfferAndSubmit(offerId: offerID, action: .accept)
```
He can also reject that transfer offer
``` swift
try bob.signForTransferOfferAndSubmit(offerId: offerID, action: .reject)
```

## Giveaway a bitmark
Bitmark SDK supports to issue and then transfer the bitmark to a receiver right after it's confirmed. We call it giveaway bitmarks. Giveaway bitmark only accepts 2 signatures transfer.
To giveaway a bitmark, specify the information for issue the bitmark, and **receiver's account**

```swift
try alice.createAndSubmitGiveawayIssue(assetFile: fileURL,
                                       accessibility: .privateAsset,
                                       propertyName: "Bitmark SDK",
                                       propertyMetadata: ["author": "Bitmark SDK developers"],
                                       toAccount: bob.accountNumber.string)
```

After the issuance is confirmed, receiver can sign for transfer offer to receive it.