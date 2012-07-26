# lombok pg documentation

Welcome to the lombok-pg documentation. If you think something is missing, feel free to add it.

lombok-pg is a collection of extensions to [lombok](http://projectlombok.org/index.html) [(source)](https://github.com/rzwitserloot/lombok) which further reduce boilerplate in Java. It is distributed together with lombok in one spicy package. lombok-pg is usually pretty much up to date with lombok, so you can enjoy all the funky stuff lombok offers ...and a bit more!

[![Build Status](https://secure.travis-ci.org/peichhorn/lombok-pg.png?branch=master)](http://travis-ci.org/peichhorn/lombok-pg)

## Extensions to lombok found in this version:

#### Annotations:

- `@Action` [[info | @Action]]
- `@AutoGenMethodStub` [[info | @AutoGenMethodStub]]
- `@BoundPropertySupport` and `@BoundSetter` [[info | @BoundPropertySupport @BoundSetter]]
- `@Builder` and `@Builder.Extension` [[info | @Builder @Builder.Extension]]
- `@DoPrivileged` [[info | @DoPrivileged]]
- `@EnumId` [[info | @EnumId]]
- `@ExtensionMethod` [[info | @ExtensionMethod]]
- `@FluentSetter` [[info | @FluentSetter]]
- `@Function` [[info | @Function]]
- `@LazyGetter` [[info | @LazyGetter]]
- `@ListenerSupport` [[info | @ListenerSupport]]
- `@WriteLock` and `@ReadLock` [[info | @WriteLock @ReadLock]]
- `@Await`, `@Signal` and `@AwaitBeforeAndSignalAfter` [[info | @Await @Signal @SignalBeforeAwaitAfter]]
- `@Predicate` [[info | @Predicate]]
- `@Rethrow` and `@Rethrows` [[info | @Rethrow @Rethrows]]
- `@Sanitize.Normalize` and `@Sanitize.With` [[info | @Sanitize]]
- `@Singleton` [[info | @Singleton]]
- `@SwingInvokeLater` and `@SwingInvokeAndWait` [[info | @SwingInvokeLater @SwingInvokeAndWait]]
- `@Validate.NotEmpty`, `@Validate.NotNull` and `@Validate.With` [[info | @Validate]]
- `@VisibleForTesting` [[info | @VisibleForTesting]]
- `@Warning` [[info | @Warning]]

#### Interfaces:

- `Application` and `JVMAgent` [[info | Application JVMAgent]]

#### Methods:

- `tuple(expr1, expr2, ...)`  [[info | Tupel]]
- `yield(object)` [[info | Yield]]


#### Base annotations from lombok:

- `@AllArgsConstructor, @RequiredArgsConstructor and @NoArgsConstructor` [info](http://projectlombok.org/features/Constructor.html)
- `@Cleanup` [info](http://projectlombok.org/features/Cleanup.html)
- `@Data` [info](http://projectlombok.org/features/Data.html)
- `@Delegate` [info](http://projectlombok.org/features/Delegate.html)
- `@EqualsAndHashcode` [info](http://projectlombok.org/features/EqualsAndHashCode.html)
- `@Getter/Setter` [info](http://projectlombok.org/features/GetterSetter.html)
- `@Getter(lazy=true)` [info](http://projectlombok.org/features/GetterLazy.html)
- `@Log` [info](http://projectlombok.org/features/Log.html)
- `@SneakyThrows` [info](http://projectlombok.org/features/SneakyThrows.html)
- `@Synchronized` [info](http://projectlombok.org/features/Synchronized.html)
- `@ToString` [info](http://projectlombok.org/features/ToString.html)


#### Base methods from lombok:

- `val` [info](http://projectlombok.org/features/val.html)

## Grab the latest version:

[[Download page | Grab the latest version]]

## Documentation:
- [Check out lombok features](http://projectlombok.org/features/)
- [Check out lombok-pg extensions](https://github.com/peichhorn/lombok-pg/wiki) ([old version](http://peichhorn.github.com/lombok-pg/))
- [[How-To prepare a lombok version, that lombok-pg can run with | Prepare lombok]]
