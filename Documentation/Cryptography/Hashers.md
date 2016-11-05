Supported :
* [MurmurHash (Murmur32)](#murmur32) for better performance.
* [SHA512](#sha512) for higher security.
 
### Murmur32
- **Murmur32** algorithm is implemented as `IFastHasher`. 
- One of the fastest hashing algorithms, if not the fastest.
- Vulnerable to collisions.
- Should be seeded with [a strong random buffer](https://github.com/undergroundwires/SafeOrbit/wiki/Random). 
- It passes the vector tests and is the true C# implementation.
- [Read more on Wikipedia](https://en.wikipedia.org/wiki/MurmurHash)

### SHA512
-  **Sha512Hasher** is the implementation of `ISafeHasher`.
- One of the strongest hashing algorithms, if not the strongest.
- It's much slower, and should be used for very sensitive data such as password.
- `SafeOrbit` implementation uses a salt for each operation.
- [There are no known collisions for SHA-512](http://crypto.stackexchange.com/questions/3049/are-there-any-known-collisions-for-the-sha-1-2-family-of-hash-functions).
- [Read more on Wikipedia](https://en.wikipedia.org/wiki/SHA-2)

