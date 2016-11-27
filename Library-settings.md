**`SafeOrbitCore`** is a singleton class where you can [change the security levels](#change-security-settings) and [start the library early](#startearly).

* [StartEarly (recommended)](#startearly-recommended)
* [Change security settings](#change-security-settings)

## StartEarly (recommended)

**For better performance**, it's **highly recommended** to start the application early in your application start with this line :
```C#
 SafeOrbitCore.Current.StartEarly();
```

The performance of the library can be improved by calling `SafeOrbitCore.StartEarly()`` method during the start of the application. This methods runs some inner ``StartEarlyTask``s that does the necesessary calculations early on, creates objects, starts filling entropy pools.
 
You can also set a protection mode from the start, see [change security settings](#change-security-settings) below.

## Change security settings

**For better security** you can enable the inner class protection against memory injections. For client side applications that it's recommended to enable it but it might be unnecesessary  for a server running in a protected enviroment as it'll lower the performance.

Self protection for **SafeOrbit** is off by default. When self protection is set to on, **SafeOrbit** will start stamping their classes against security attacks 

You can change change the protection mode any time you'd like:

```C#
 SafeOrbitCore.Current.Factory.ProtectionMode = SafeContainerProtectionMode.FullProtection;
```

**SafeOrbit** as a class library is secured as default against memory or code injections. The inner classes or **SafeOrbit** are provided by a [SafeContainer](#SafeContainer#) that provides injection detection.