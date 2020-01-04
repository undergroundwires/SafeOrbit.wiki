# SafeObject

**SafeObject** represents an object that can **detect and alert** memory injections to itself.

**`SafeObject`** is a class that provides locking pattern to access object in a thread safe matter. It uses `IInjectionProtector` internally that checks if the object is safe (not injected in the memory) on each access to the object. The security mode can be changed dynamically or in the constructor.

**Caution** : This class should not be used for strings or binaries (`byte[]`). Use the better classes that's specifically designed for this purposes : `SafeString` and `SafeBytes`.

## Usage

```C#
            var safeObject = new SafeObject<Customer>(/*leaving default instance empty in constructor to get a new instance*/);
            //you can alternatively use an existing instance to protect: new SafeObject&lt;TObject&gt;(new InitialSafeObjectSettings(initialValue, true));
            //each change to the object's state or code must be using ApplyChanges
            safeObject.ApplyChanges((customer) => customer.Id = 5);
            //retrieve safe data
            var customerId = safeObject.Object.Id; //returns 5 or alerts if any injection is detected
```

### Advanced usage

#### Alert channel

You can specify the channel that `SafeObject` will notify you about the detections.

```C#
            //if the object's Id property becomes 0 by any non-applied change,
            //the SafeObject instance will alert a memory injection depending on its protection mode.
            safeObject.SetProtectionMode(SafeObjectProtectionMode.StateAndCode); //changes its protection mode to no protection
            //you can change the alert channel:
            safeObject.AlertChannel = InjectionAlertChannel.DebugWrite; //any detected injections will be alerted using the alert channel
```

#### Disable tracking

You can even change/disable the protection mode dynamically.

```C#
       safeObject.SetProtectionMode(SafeObjectProtectionMode.NoProtection); //stops the protection of object,
       //SafeObject will never alert when it's not protected.
       var willAlert = safeObject.CanAlert; //returns false as the instance will only alert when it's protected.
```

## See also

* [Integration tests](https://github.com/undergroundwires/SafeOrbit/blob/master/src/tests/IntegrationTests/Memory/SafeObject/SafeObjectTests.cs) (example usages)
* [Unit tests](https://github.com/undergroundwires/SafeOrbit/blob/master/src/tests/UnitTests/Memory/SafeObject/SafeObjectTests.cs) (expected behavior)
