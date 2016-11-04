There are **Aes** and **Blowfish** implementations to provide stronger and faster security. They are  are pretty easy-to use and are implemented in a secure way. They can be used synchronously and asynchronously.

* [Aes the `ISafeEncryptor`](#aes-the-isafeencrpytor)
* [Blowfish the `IFastEncryptor`](#blowfish-the-ifastencryptor)

#### Aes the `ISafeEncrpytor`

**`ISafeEncryptor`** abstracts an encryption operation which is designed to be slower to be more secure.
Use it when you choose more security over performance (for most sensitive data).

**`AesEncryptor`** is the implementation of `ISafeEncryptor`. It uses =>
 - 256 bit key
 - random IV for each encryption
 - secures the key with with 100 iterations of Pbkdf2 key derivation function.

#### Blowfish the `IFastEncryptor`

**`IFastEncryptor`** abstracts a secure and faster encryption alghoritm.

Use it when the performance is also important as security.
It's implementation,**`Blowfish`**, passes vector tests and can use different cipher modes.

The default `CBC` mode uses a random IV while `ECB` (**not recommended**) has no IV protection.

#### Asynchronous encryption
Encryption algorithms implement `ICryptoTransform` and write a sequence of bytes to the memory stream asynchronously in the [cryptostream](https://msdn.microsoft.com/en-us/library/hh472379(v=vs.110).aspx).