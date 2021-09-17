This document is to describe the security concern developer need to take care of when coding, current it is organized by a list or [security review issues](https://github.com/darwinia-network/darwinia/labels/F1-security%20%F0%9F%91%AE%E2%80%8D%E2%99%80%EF%B8%8F)

They can be classified into the following categories:
+ A. [Imbalance and OnUnbalance](https://github.com/darwinia-network/darwinia/issues/168)
+ [B.](#overflow_checking) [Overflow Checking](https://github.com/darwinia-network/darwinia/issues/315)
    - 1. Using checked arithmetics instead of direct arithmetics, e.g. [check_add](https://substrate.dev/rustdocs/master/sp_arithmetic/traits/trait.CheckedAdd.html)
    - 2. It the requirement need to use checked mul and max value to give a saturated mul operation over supported types, can use [Saturating](https://substrate.dev/rustdocs/master/sp_arithmetic/traits/trait.Saturating.html)
    - 3. Refer Substrate's Safe Math document: https://substrate.dev/recipes/3-entrees/safemath.html

+ C. Unique storage names to pallets

+ D. [Extrinsics must not cause a panic in runtime logic](https://substrate.dev/docs/en/development/module/execution#executing-extrinsics)

    - e.g. Should avoid using ```unwrap()``` and ```assert!``` etc. in runtime calls, Refer [Issue #153](https://github.com/darwinia-network/darwinia/issues/153)

    - > Extrinsics must not cause a panic in the runtime logic or else the system becomes vulnerable to attacks where users can trigger computational execution without any punishment.

+ E. Check all the side effects caused by Err
    - [Issue 177](https://github.com/darwinia-network/darwinia/issues/177)

    - Example: https://github.com/darwinia-network/darwinia/pull/182

    - There are suggestions to prefix the methods that modify chain state. e.g. [modification method in staking](https://github.com/darwinia-network/darwinia/blob/icefrog/srml/staking/src/lib.rs#L1278)

    - https://substrate.dev/docs/en/overview/transaction-lifecycle

        - > Remember that with Substrate, token transfers are not the only state transitions: any information can be written to a block. execute_block should never panic, and if a call to a module returns Err, it will be finalized and changes to storage will not be reverted. This is because reverting changes would require that each node copy storage at every block.

        - > When you are going to modify storage, the best practice is to do every check necessary to ensure that the call will succeed, execute all the storage changes, and finally emit an event so you know that the function has not returned early. For an example, see the transfer (code) function in the balances module - all checks are performed before touching storage.

        - > If you are designing your own modules, you have the responsibility to ensure that invalid extrinsics never panic and never modify module state when returning Err. A correctly implemented module may also secure a bond to penalize malicious parties from submitting invalid extrinsics in the first place (preventing DoS attacks).

    - https://substrate.dev/substrate-collectables-workshop/#/1/storing-a-value?id=result
    
    - Solution: Using `utilities::with_transaction_result`, [sample](https://github.com/darwinia-network/darwinia-common/pull/465/files#diff-3bdb1e0936cf5cd67fcda196b879326d166a6b2f10bb8efbf52695303e89e557R269)

+ F. unstable output functions:

    - https://github.com/darwinia-network/darwinia/issues/481

+ G. Do not use Option in StorageIterator, [example](https://github.com/darwinia-network/darwinia-common/commit/05efcb7941c7914bccdb9aa32dfbd20d22b20962#diff-32ce5961608780655bf3e00b2cc07d59R274)

+ H. When some dispatch call want to some smart contract, should avoid possibilities of infinite loop, e.g. callback to some user defined contracts. Refer. https://github.com/darwinia-network/darwinia-common/issues/639

References: https://github.com/ParityAsia/wiki-faq/blob/master/audit-checklist.md