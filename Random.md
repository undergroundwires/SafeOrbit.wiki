Both **SafeRandom** and **FastRandom** abstracts are cryptographically secure random generators.

**How it works**
For random, combination of different entropy pools are used that includes [`RNGCryptoServiceProvider`](https://msdn.microsoft.com/en-us/library/system.security.cryptography.rngcryptoserviceprovider(v=vs.110).aspx). While **SafeRandom** gets the entropy dynamically, **FastRandom** uses a secure caching strategy.

This implementation is based on [**`tinhat`**](https://github.com/rahvee/tinhat) which is also open source and [MIT-licensed](https://github.com/rahvee/tinhat/blob/master/LICENSE). Keep in my mind that `SafeOrbit` uses a **modified** version of `tinhat`.