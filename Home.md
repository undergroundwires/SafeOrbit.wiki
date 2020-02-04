# SafeOrbit wiki

## Differences between platforms

|                 Platform |  .NET 4.5+   | .NET Std 2.0 | .NET Std 1.6 |
|-------------------------:|:------------:|:------------:|:-----------:|
|            Full security |     ✔        |       ✔     |       ✔     |
|  Exception serialization |     ✔        |       ✔     |       ✖     |
|   Non zero bytes randoms |     ✔        |       ✔     |       ✖     |

## [Contribute](./Contribute)

- [Open issues](https://github.com/undergroundwires/SafeOrbit/issues)
- [Join the coding process](./Contribute.md#join-the-coding-process)
  - [Fork it](./Contribute#fork-it)
  - [Coding conventions](./Contribute#coding-conventions)
    - [Constructor injection](./Contribute#constructor-injection)
      - [Suggested pattern](./Contribute#suggested-pattern)
  - [Tests](./Contribute#tests)

## Library

- [**Library Settings**](./Library-settings)
  - [StartEarly](./Library-settings#startearly-recommended) **(recommended)**
  - [Change security settings](./Library-settings#change-security-settings)

## Memory

- [SafeString](./SafeString)
- [SafeBytes](./SafeBytes)
- [SafeObject](./SafeObject)
- [SafeMemoryStream](./SafeMemoryStream)
- [InjectionDetector](./InjectionDetector)

## Cryptography

- [Encryption](./Encryption)
  - [AES-256](./Encryption#aes-the-isafeencrpytor)
  - [Blowfish](./Encryption#blowfish-the-ifastencryptor)
- [Hashers](./Hashers)
  - [MurmurHash (Murmur32)](./Hashers#murmur32-the-ifasthasher)
  - [SHA512](./Hashers#sha512-the-isafehasher)
- [Random](./Random)
