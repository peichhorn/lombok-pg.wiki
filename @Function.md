# @Function

## Overview

This annotation allows for a class to be automatically wrapped as an anonymous class, allowing the caller to pass it as an argument to a method that accepts a 'function'.

## Example

### With Lombok

``` java
import lombok.ExtensionMethod;
import lombok.Function;
import java.util.Arrays;
import lombok.Functions.Function1;
import static lombok.Yield.yield;

@ExtensionMethod(Operations.class)
public class FunctionExample {

  public static void main(String[] args) {
    new String[] { "john", "james", "eddie" }.toList().filter(startsWith("j")).map(toUpperCase()).print('-');
    // outputs "JOHN-JAMES"
  }

  @Function
  private static boolean startsWith(String element, String _prefix) {
    return element.startsWith(_prefix);
  }

  @Function
  private static String toUpperCase(String element) {
    return element.toUpperCase();
  }
}

public class Operations {

  public static <T> Iterable<T> filter(final Iterable<T> list, final Function1<T, Boolean> filter) {
    for (T element : list) if (filter.apply(element)) yield(element);
  }

  public static <S, T> Iterable<T> map(final Iterable<S> list, final Function1<S, T> mapping) {
    for (S element : list) yield(mapping.apply(element));
  }

  public static <T> Iterable<T> toList(final T[] array) {
    return Arrays.asList(array);
  }

  public static <T> void print(final Iterable<T> list, final char delimiter) {
    StringBuilder sb = new StringBuilder();
    for (T element : list) {
      sb.append(element.toString()).append(delimiter);
    }
    System.out.println(sb.length() > 0 ? sb.substring(0, sb.length() - 1) : "");
  }
}
```

### Vanilla Java

``` java
import java.util.Arrays;
import lombok.Functions.Function1;

public class Main {

  public static void main(String[] args) {

    Operations.print(Operations.map(Operations.filter(Operations.toList(new String[]{"john", "james", "eddie"}), artsWith("j")), toUpperCase()), '-');
    // outputs "JOHN-JAMES"
  }

  @java.lang.SuppressWarnings("all")
  private static lombok.Functions.Function1<String, java.lang.Boolean> startsWith(final String _prefix) {
    return new lombok.Functions.Function1<String, java.lang.Boolean>(){
      
      public java.lang.Boolean apply(final String element) {
        return element.startsWith(_prefix);
      }
    };
  }

  @java.lang.SuppressWarnings("all")
  private static lombok.Functions.Function1<String, String> toUpperCase() {
    return new lombok.Functions.Function1<String, String>(){
      
      public String apply(final String element) {
        return element.toUpperCase();
      }
    };
  }
}

public class Operations {
  // same as above
  // see also Yield.yield() - https://github.com/peichhorn/lombok-pg/wiki/Yield
  // see also @ExtensionMethod - https://github.com/peichhorn/lombok-pg/wiki/%40ExtensionMethod
}
```

## Behind the Scenes

You may pass functions to other functions, creating higher order functions and monads. Furthermore closures are possible, just prefix a function's argument name with an underscore (_) to specify, as seen in the example above.

## Configuration

Nothing to configure yet.

***