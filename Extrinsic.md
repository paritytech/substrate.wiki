_Extrinsic_ is a [Substrate](https://github.com/paritytech/substrate/wiki/Substrate) specific generalization of the _transaction_ term from the blockchain world.

In classic cryptocurrency blockchains, blocks usually contain transactions to transfer funds from one account to another. But Substrate is way more flexible than that. Basically, Substrate itself neither expects nor defines any specific transaction format. To reflect that, we use the term _extrinsic_ (as opposed to intrinsic) meaning that it's something from the outer world. 

For example, default runtime for Polkadot expects extrinsics to be of a certain format. For more info, see the [Extrinsic Format](https://github.com/paritytech/substrate/wiki/Extrinsic-format). Still, please keep in mind that it's not the only possible option. Other chains may define a different format more suitable for their needs.

Extrinsics are expected to be decodable. See the `Decode` trait.

**Note:** It may seem strange, but currently, Substrate does not define how extrinsics should be encoded. In case of a Polkadot, extrinsics are formed and encoded in the JS part of the code, so you would not find this in the Rust codebase.

### Future-proof

In Polkadot runtime, extrinsics are said to be future-proof. Basically, that means that the actual details of the extrinsic are defined by the runtime, whereas external logic, such as network or storage, treats and handles them as opaque byte vectors.

This allows us to update or extend extrinsic definition by changing the runtime only, without forcing clients to update their software.

### Checked vs Unchecked vs Bare

TODO
