Runtime is a part of the code that contains the business logic of the chain.

Runtime may be seen as an independent library with quite a thin API. Almost all interaction between Substrate and runtime is done by calling one of the functions defined in the [`impl_stubs!`](https://github.com/paritytech/substrate/wiki/impl_stubs!).

Runtime defines what data are stored in the chain, how [extrinsics](https://github.com/paritytech/substrate/wiki/Extrinsic) are interpreted and how state transitions are performed.