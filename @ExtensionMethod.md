# @ExtensionMethod

# - WORK IN PROGRESS - (Initial copy of old documentation)

## Overview

This annotation allows you to use [extension methods](http://en.wikipedia.org/wiki/Extension_method) in Java.

## Usage

### With Lombok

```
import lombok.ExtensionMethod;
import java.util.Arrays;

@ExtensionMethod({Arrays.class, ExtensionMethodExample.Objects.class})
class ExtensionMethodExample {

  private void nullCoalescing() {
    String name = null;
    String value = name.orElse("John Doe");
  }

  private void arrayExtension() {
    long[] values = new long[] { 5, 9, 2, 7 };
    values.copyOf(3).sort();
  }
  
  private boolean customExtension(String s) {
    return s.isOneOf("foo", "bar");
  }
  
  static class Objects {
    public static boolean isOneOf(Object object, Object... possibleValues) {
      if (possibleValues != null) for (Object possibleValue : possibleValues) {
        if (object.equals(possibleValue)) return true;
      }
      return false;
    }

    public static T orElse(final T value, final T elseValue) {
      return value != null ? value : elseValue;
    }
  }
}
```

### Vanilla Java

```
import java.util.Arrays;

class ExtensionMethodExample {

  private void nullCoalescing() {
    String name = null;
    String value = ExtensionMethodExample.Objects.orElse(name, "John Doe");
  }

  private void arrayExtension() {
    long[] values = new long[] { 5, 9, 2, 7 };
    Arrays.sort(Arrays.copyOf(values, 3));
  }
  
  private boolean customExtension(String s) {
    return ExtensionMethodExample.Objects.isOneOf(s, "foo", "bar");
  }
  
  static class Objects {
    public static boolean isOneOf(Object object, Object... possibleValues) {
      if (possibleValues != null) for (Object possibleValue : possibleValues) {
        if (object.equals(possibleValue)) return true;
      }
      return false;
    }

    public static T orElse(final T value, final T elseValue) {
      return value != null ? value : elseValue;
    }
  }
}
```