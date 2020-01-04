# SafeContainer

**`SafeContainer`** is a dependency container that detects injections to its instances.
- [SafeContainer](#safecontainer)
  - [How to use](#how-to-use)
    - [Change security settings](#change-security-settings)
  - [How it works internally](#how-it-works-internally)
  - [See also](#see-also)

## How to use

### Change security settings

The security mode any of the `SafeContainer` can be disabled via calling `container.SetProtectionMode(SafeContainerProtectionMode.NonProtection)` for the instance. It can also be re-enabled by calling `container.SetProtectionMode(SafeContainerProtectionMode.FullProtection)`.

This class is used widely in `SafeOrbit` for dependency injection pattern, [you can change the inner injection protection](#change-security-settings) of `SafeOrbit` as well.

## How it works internally

**`SafeContainer`** saves the information (code, state) of the object. This operation is called **stamping** (`IStamp`) and handled by `IStamper`. 

Each stamp is hashed with salts. Stamps are created depending of the instance life time.

**`SafeContainer`** protects the stamps via (`SafeObject`)[https://github.com/undergroundwires/SafeOrbit/wiki/SafeObject] instance.

It uses (`InjectionProtector`)[https://github.com/undergroundwires/SafeOrbit/wiki/InjectionDetector] to protect its instances and instance creation logic. 

## See also

- [Integration tests](https://github.com/undergroundwires/SafeOrbit/blob/master/src/tests/IntegrationTests/Memory/SafeContainer/SafeContainerTests.cs) (example usages)
- [Unit tests](https://github.com/undergroundwires/SafeOrbit/blob/master/src/tests/UnitTests/Memory/SafeContainer/SafeContainerTests.cs) (expected behavior)
