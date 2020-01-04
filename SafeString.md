# SafeString : Protect your strings

`SafeString` represents an encrypted string that's not leaked in the memory. It has more advantages than similar classes because of the security design of the application. It's modifiable and can work with [different encodings](#supported-encodings#).

**Example usage:**

```C#
 var safeString = new SafeString();
 safeString.Append('t');
 safeString.Append('e');
 safeString.Append("st");
 //safeString will hold encrypted "test" text
  ```

`SafeString` uses [`SafeBytes`](#safebytes-protect-every-single-byte) as its internal data storage. That makes `SafeString` safe to both modify and compare with other `string` and `SafeString` instances.

## SafeString vs [System.Security.SecureString](https://msdn.microsoft.com/en-us/library/system.security.securestring(v=vs.110).aspx) 

|                              | SecureString | SafeString |
|------------------------------|-------------|------------|
|  Supports multiple encodings |      ✖      |     ✔      |
|      Safely character insert |       ✖     |     ✔      |
|      Safely character remove |       ✖     |     ✔      |
|                Safely equals |       ✖     |     ✔      |
|              Safely retrieve |       ✖     |     ✔      |
|         Unlimited characters |       ✖     |     ✔      |

## Safe to modify

`SecureString` is only char appendable and you need to reveal the sensitive information in order to be able to modify it. But `SafeString` can be safely modified by inserting chars/strings/bytes, deleting, replacing and more.

## Safe to compare

`SecureString`'s are not comparable with each other. But the security design and architecture of `SafeString` makes it safe to compare with another sensitive information in a secure context. The equality checks provides protection against timing attacks.

## Retrieve the protected data

`SecureString` is not retrievable, but `SafeString` is. You can use a built-in `SafeStringToStringMarshaler` class to do this. The marshaler is a disposable `string`, it promises the total removal of the data from the memory after disposing it. **Important :** `SafeStringToStringMarshaler` should be used very carefully it's probably not a good idea to reveal information in the memory even though it appears in milliseconds.

## Supported encodings

* **Ascii** : Standard ASCII.
* **Utf16LittleEndian** : UTF-16 with little endian byte order
* **Utf16BigEndian** : UTF-16 with big endian byte order

## See also

* [Integration tests](https://github.com/undergroundwires/SafeOrbit/blob/master/src/tests/IntegrationTests/Memory/SafeString/SafeStringTests.cs) (example usages)
* [Unit tests](https://github.com/undergroundwires/SafeOrbit/blob/master/src/tests/UnitTests/Memory/SafeString/SafeStringTests.cs) (expected behavior)