# InjectionDetector

You can scan and alert the injections using [`InjectionDetector`](#injection-detector) in lower levels. However, it's  **recommended** to use [`SafeObject`](#safeobject#) for the object you want to track.

**`InjectionProtector`** is the lowest level of injection detection. It's consumed by both `SafeObject` and `SafeContainer`. It keeps track of the state or IL-code of any class, stamps them regularly and validates that the class/object is not injected by comparing last stamps.

**Example:**

```C#
    var obj = new[] {5, 10};
    var protector = new InjectionProtector(protectCode: true, protectState:true);
    protector.NotifyChanges(obj);
    protector.AlertChannel = InjectionAlertChannel.ThrowException;
    protector.AlertUnnotifiedChanges(obj); //does not throw
    obj[1] = 5;
    protector.AlertUnnotifiedChanges(obj); //throws as the change is not notified.
```

**Example:**

Let's say that we have `UserCredentials` that holds sensitive data, and we want to secure this class in the memory.

```C#
    var credentials = new SafeObject<UserCredentials>(); // Creates a new instance of UserCredentials
    credentials.Object.Username = "newUserName"; // Modify the inner object
    credentials.Object.Password = "safePassword";
    credentials.VerifyChanges(); // Stamps changes
    credentials.CloseToAllChanges(); // Closes the object to further modifications (note that VerifyChanges cannot be used after this method is called)
```

You can use the `InitialSafeObjectSettings` class to set an existing instance of `UserCredentials` or more:

```C#
    var safeUserCredentials = new SafeObject<UserCredentials>(new InitialSafeObjectSettings
    {
        InitialValue = existingUserCredentials,
        IsModifiable = true,
        ProtectionMode = SafeObjectProtectionMode.StateAndCode
    }); //secures the "existingUserCredentials"
```

You can change the protection level depending on an object. For example if your object is stateless, there is no reason to protect the state and you can set the protection mode initially to `SafeObjectProtectionMode.JustCode` or use `safeObject.SetProtectionMode(SafeObjectProtectionMode.JustCode)` dynamically.

## Closer look

- [Integration tests](https://github.com/undergroundwires/SafeOrbit/blob/master/src/tests/IntegrationTests/Memory/InjectionDetector/InjectionDetectorTests.cs) (example usages)
- [Unit tests](https://github.com/undergroundwires/SafeOrbit/blob/master/src/tests/UnitTests/Memory/InjectionDetector/InjectionDetectorTests.cs) (expected behavior)
