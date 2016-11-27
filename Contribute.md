# How to contribute
* [Open issues](https://github.com/undergroundwires/SafeOrbit/issues)
* [Join the coding process](#join-the-coding-process)
 * [Fork it](#fork-it)
 * [Coding conventions](#coding-conventions)
   * [Constructor injection](#constructor-injection)
          * [Suggested pattern](#suggested-pattern)
   * [Tests](#tests)
 * [Contact me](#contact-me)
* [Donate](#donate)

## Join the coding process

### Fork it

1. Fork it.
2. Create a branch (`git checkout -b my_safeorbit_branch`)
3. Commit your changes (`git commit -am "Added cool stuff"`)
4. Push to the branch (`git push origin my_safeorbit_branch`)
5. Open a [Pull Request](https://github.com/undergroundwires/SafeOrbit/pulls)
6. Relax and wait

### Coding conventions

### Constructor injection
`SafeOrbit` uses a constructor injection pattern for more testability and inner security.

#### Suggested pattern

`SafeOrbit` uses a very simple and easy way to achieving testability : internal constructors for dependencies/tests, parameterless constructors for production.

1. You create your unit-testable internal constructor and inject dependencies **for internal test mode**:
2. You inject the dependencies from constructors **for the production mode**. It allows the library user to use the simple constructors and makes the library take advantage of ``SafeContainer`` protection:

```C#
public class Class
{
   //for internal testing
   private readonly IInjectedService _injectedService; //consume this
   internal Class(IInjectedService injectedService)
   {
      _injectedService = injectedService; 
   }
   
   //for production mode 
   public class { } : this(LibraryManagement.Factory.Get<IInjectedService>()); 
}
```

3. If the type is not registered in the library then you must register it in **``FactoryBootstrapper.cs``** as following : 
```C#
    public class FactoryBootstrapper
    {
        public static void Bootstrap(ISafeContainer safeContainer)
        {
          ..
          safeContainer.Register<IInjectedService, InjectedService>();
          ..
         }
     }
```

See also : ``SafeContainer``

### Tests
It's much appreciated that you test your code. There are three kind of tests for `SafeOrbit`:
 1. **Unit tests :** Unit tests for the code/functionality of a single class. See [suggested pattern](#suggested+pattern) for creating unit testable classes. `SafeOrbit.UnitTests` is aware of internal code of `SafeOrbit`.
 2. **Integration tests :** Tests where you test classes with satisfied dependencies and their integration. This library is not aware of internal code of `SafeOrbit.IntegrationTests`.
 3. **Performance tests :** These are experimental tests and the results may vary for the computers. You can measure and test the performance of the classes against a target goal. `SafeOrbit.PerformanceTests` is **not** aware of internal code of `SafeOrbit`.
 4. **Test apps :** They exist in tests/apps folder and they're stand-alone app's that tests and shows data.

### Strong name signing
All SafeOrbit assemblies are [strong-named](http://msdn.microsoft.com/en-us/library/wd40t7ad.aspx).

The private key is not shared in the repository and the signing only occurs on `RELEASE` builds. As long as you build to `DEBUG` you'll be able to compile and run your code.

It's done for two reasons :

1. _Identity_. To maintain type identity with previous versions of our assemblies that's been shipped as various versions. It provides the ability to consume and run libraries built against the previous identities.

2. _Compatibility_. To enable assemblies to be referenced by strong-named assemblies

2. _Centralization_. You're free to modify and/or use SafeOrbit's code anywhere. However I want to centralize the publishing of the library to ensure the quality.

### Contact me
Contact me at `undergroundwires@safeorb.it` for further questions.

Enjoy coding!

## Donate
You can also support the project by buying me a coffee

[![](https://raw.githubusercontent.com/undergroundwires/SafeOrbit/master/docs/img/paypal_donate.png)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CXXENGW8QMABC)

