`decl_storage!` is a macro that defines module specific data entries to be stored on-chain. It is part of the initial set of runtime module libraries included in this repository, but is not required for substrate runtimes and is purely a tool for convenience.

### Introduction to persistent storage

The sole purpose of any blockchain is to provide an interface to store some data in a verifiable and globally irreversible way. When we speak about cryptocurrencies, such storage would typically contain account keys and their actual balances. Generally speaking, you may store arbitrary data, as long as its data type is serializable in Substrate terms, i.e. implements `Encode` and `Decode` traits.

Such storage may be altered from runtime when executing an extrinsic, or, in some cases, from the outside.

Internally such storage is represented by some persistent data structure. That means that data is stored in a series of snapshots, each of them may be accessed at a later point in time, but once created snapshots are considered irreversible.

For programmers, the easiest way to grasp the idea is to associate it with how Git works. Here, for the sake of simplicity, treat git commit as a block. When working with a Git repo, you have access to the individual commits by their hashes. You may check out particular commit and obtain the snapshot of all files in a repo at that particular point in time. You may also edit some files, add them to the index and commit to the repository. Note, that once pushed upstream, such commit is considered persistent (irreversible). 

In the same manner, you may modify the storage during the block creation phase and then, once the block is sealed, such storage is considered irreversible. You may switch back to any point in block history and get values actual for that block.

So, the most important thing to understand is that in such persistent storage data is never lost. It may be overwritten by new values, but older ones would still remain in the history.

### How to use `decl_storage!` 

The easiest way to understand the syntax of this macro is to look at examples of how it's used in the real code. Below are two examples that are taken from the Substrate modules `runtime/timestamp` and `runtime/system`.

```rust
decl_storage! {
	trait Store for Module<T: Trait>;
	pub Now get(now): b"tim:val" => required T::Moment;

	// The minimum (and advised) period between blocks.
	pub BlockPeriod get(block_period): b"tim:block_period" => required T::Moment;

	// Did the timestamp get updated in this block?
	DidUpdate: b"tim:did" => default bool;
}
```

```rust
decl_storage! {
	trait Store for Module<T: Trait>;

	pub AccountNonce get(account_nonce): b"sys:non" => default map [ T::AccountId => T::Index ];
	pub BlockHash get(block_hash): b"sys:old" => required map [ T::BlockNumber => T::Hash ];

	pub ExtrinsicIndex get(extrinsic_index): b"sys:xti" => required u32;
	pub ExtrinsicData get(extrinsic_data): b"sys:xtd" => required map [ u32 => Vec<u8> ];
	RandomSeed get(random_seed): b"sys:rnd" => required T::Hash;
	
	// The current block number being processed. Set by `execute_block`.
	Number get(block_number): b"sys:num" => required T::BlockNumber;
	ParentHash get(parent_hash): b"sys:pha" => required T::Hash;
	ExtrinsicsRoot get(extrinsics_root): b"sys:txr" => required T::Hash;
	Digest get(digest): b"sys:dig" => default T::Digest;
}
```
