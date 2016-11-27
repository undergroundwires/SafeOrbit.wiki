Both **`SafeRandom`** and **`FastRandom`** are cryptographically secure random generators. Only use `SafeRandom` for keys and other things that don't require a large number of bytes quickly. `FastRandom` for everything else.

## Why to use
What if your OS crypto random has in any way been undermined (for example, by a nefarious government agency, or simple incompetence)?

`SafeOrbit` guarantees not to reduce the strength of your crypto random. It has the ability to improve the strength of your crypto random. 

## FastRandom
**FastRandom** returns cryptographically strong random data. It's about 1000x times faster than **SafeRandom**.

For general purposes, **FastRandom** is recommended because of its performance characteristics, but for extremely strong keys and other things that don't require a large number of bytes quickly,  **SafeRandom** is recommended instead.

## SafeRandom
**SafeRandom** returns cryptographically strong random data, never to exceed the number of bytes available from the specified entropy sources.  This can cause slow generation, and is recommended only for generating extremely strong keys and other things that don't require a large number of bytes quickly.  This is CPU intensive. For general purposes, see **FastRandom** instead.

## Lower levels : `RandomNumberGenerator`'s

Both `SafeRandom` and `FastRandom` implements `ICryptoRandom`. They're simple wrappers for `SafeRandomGenerator` and `FastRandomGenerator`. Both `SafeRandomGenerator` and `FastRandomGenerator` inherits `RandomNumberGenerator` and you can as well use them too, but they don't provide as much functionality as its `ICryptoRandom` wrappers.

## RNG Comparisons
* The OS crypto API is obviously the fastest, and very strong, except perhaps if the OS or hardware manufacturers have backdoor'd it.  So it should always be used, but not exclusively.
* The bouncy castle `ThreadedSeedGenerator` output is not very random.
* `SafeOrbit` `ThreadSchedulerRng` seems to produce good entropy, but rather slowly.
* `SafeOrbit` `ThreadedSeedGeneratorRng` is a wrapper around bouncy castle `ThreadedSeedGenerator`, which collects 8x more data than necessary, and mixes it all together, to create hopefully one good output random stream.

** Sample Performance ** (Max OSX 10.9.4 Mavericks, Intel Core i5)

|                    AlgorithmName | bits per bit | elapsed sec | effective rate |
|----------------------------------|--------------|-------------|----------------|
|              FastRandomGenerator |        0.999 |       0.006 |   1.47 MiB/sec |
|              SafeRandomGenerator |        1.000 |      36.799 |   222.61 B/sec |
|   SystemRNGCryptoServiceProvider |        0.999 |       0.002 |   4.89 MiB/sec |
|         RNGCryptoServiceProvider |        1.000 |       0.001 |   9.08 MiB/sec |
|         ThreadedSeedGeneratorRNG |        0.984 |       2.047 |   3.94 KiB/sec |
|      ThreadedSeedGenerator(fast) |        0.130 |       0.001 | 725.12 KiB/sec |
|      ThreadedSeedGenerator(slow) |        0.979 |       0.004 |   2.22 MiB/sec |
|               ThreadSchedulerRng |        1.000 |      73.829 |   110.92 B/sec |
|                    ticks bit # 0 |        0.000 |      73.364 |     0.00 B/sec |
|                    ticks bit # 1 |        0.999 |      73.364 |   111.55 B/sec |
|                    ticks bit # 2 |        0.999 |      73.364 |   111.54 B/sec |
|                    ticks bit # 3 |        0.999 |      73.364 |   111.59 B/sec |
|                    ticks bit # 4 |        1.000 |      73.364 |   111.65 B/sec |
|                    ticks bit # 5 |        0.999 |      73.364 |   111.58 B/sec |
|                    ticks bit # 6 |        1.000 |      73.364 |   111.62 B/sec |
|                    ticks bit # 7 |        0.999 |      73.364 |   111.55 B/sec |
|                    ticks bit # 8 |        0.994 |      73.364 |   110.96 B/sec |
|                    ticks bit # 9 |        0.995 |      73.364 |   111.15 B/sec |
|                    ticks bit #10 |        0.972 |      73.364 |   108.54 B/sec |
|                    ticks bit #11 |        0.912 |      73.364 |   101.89 B/sec |
|                    ticks bit #12 |        0.703 |      73.364 |    78.55 B/sec |
|                    ticks bit #13 |        0.482 |      73.364 |    53.82 B/sec |

See to run the tests : [RandomComparisonApp](https://github.com/undergroundwires/SafeOrbit/tree/master/src/tests/apps/RandomComparisonApp)

## How it works
For random, combination of different entropy pools are used that includes [`RNGCryptoServiceProvider`](https://msdn.microsoft.com/en-us/library/system.security.cryptography.rngcryptoserviceprovider(v=vs.110).aspx). While **SafeRandom** gets the entropy dynamically, **FastRandom** uses a secure caching strategy.

This implementation is based on a modified version of [**`tinhat`**](https://github.com/rahvee/tinhat) which is also open source and [MIT-licensed](https://github.com/rahvee/tinhat/blob/master/LICENSE). 