# SafeOrbit wiki

## Differences between platforms


|                 Platform |  .NET 4.5+   | .NET Std 2.0 | .NET Std 1.6 |
|-------------------------:|:------------:|:------------:|:-----------:|
|            Full security |     ✔        |       ✔     |       ✔     |
|  Exception serialization |     ✔        |       ✔     |       ✖     |
|   Non zero bytes randoms |     ✔        |       ✔     |       ✖     |

## [Contribute](./Contribute.md)

* [Open issues](https://github.com/undergroundwires/SafeOrbit/issues)
* [Join the coding process](./Contribute.md#join-the-coding-process)
  * [Fork it](./Contribute.md#fork-it)
  * [Coding conventions](./Contribute.md#coding-conventions)
    * [Constructor injection](./Contribute.md#constructor-injection)
      * [Suggested pattern](./Contribute.md#suggested-pattern)
  * [Tests](./Contribute.md#tests)
  * [Contact me](./Contribute.md#contact-me)

## Library

* [**Library Settings**](./Library-settings.md)
  * [StartEarly](./Library-settings.md#startearly-recommended) **(recommended)**
  * [Change security settings](./Library-settings.md#change-security-settings)

## Memory

* [SafeString](./SafeString.md)
* [SafeBytes](./SafeBytes.md)
* [SafeObject](./SafeObject.md)
* [SafeMemoryStream](./SafeMemoryStream.md)
* [InjectionDetector](./InjectionDetector.md)

## Cryptography

* [Encryption](./Encryption.md)
  * [AES-256](./Encryption.md#aes-the-isafeencrpytor)
  * [Blowfish](./Encryption.md#blowfish-the-ifastencryptor)
* [Hashers](./Hashers)
  * [MurmurHash (Murmur32)](./Hashers.md#murmur32)
  * [SHA512](./Hashers.md#sha512)
* [Random](./Random.md)
