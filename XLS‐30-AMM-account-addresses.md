After a test network reset, you can re-create settings and data. AMM accounts may not use the same addresses after the reset.

**Q:** How are AMM account addresses generated?

**A:** It's based on a hash of the two assets (currency + issuer) plus a counter / nonce in case of collision. It's effectively deterministic if there are no collisions, but non-deterministic if there are.