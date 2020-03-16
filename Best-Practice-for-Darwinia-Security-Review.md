This document is to describe the security concern developer need to take care of when coding, current it is organized by a list or [security review issues](https://github.com/darwinia-network/darwinia/labels/F1-security%20%F0%9F%91%AE%E2%80%8D%E2%99%80%EF%B8%8F)

They can be classified into the following categories:
+ A. [Imbalance and OnUnbalance](https://github.com/darwinia-network/darwinia/issues/168)
+ [B.](#overflow_checking) [Overflow Checking](https://github.com/darwinia-network/darwinia/issues/315)
    - 1. Using checked arithmetics instead of direct arithmetics, e.g. [check_add](https://substrate.dev/rustdocs/master/sp_arithmetic/traits/trait.CheckedAdd.html)
    - 2. It the requirement need to use checked mul and max value to give a saturated mul operation over supported types, can use [Saturating](https://substrate.dev/rustdocs/master/sp_arithmetic/traits/trait.Saturating.html)
    - 3. Refer Substrate's Safe Math document: https://substrate.dev/recipes/3-entrees/safemath.html

+ Unique storage names to pallets