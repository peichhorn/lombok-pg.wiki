# @Function

# - WORK IN PROGRESS - (Initial copy of old documentation)

## Overview

This annotation allows for a class to be automatically wrapped as an anonymous class, allowing the caller to pass it as an argument to a method that accepts a 'function'.

## Usage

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

  @java.lang.SuppressWarnings("all")
  public static <T>Iterable<T> filter(final Iterable<T> list, final Function1<T, Boolean> filter) {		
    class $YielderFilter implements java.util.Iterator<T>, java.lang.Iterable<T>, java.io.Closeable {
      private T element;
      @java.lang.SuppressWarnings("all")
      private java.util.Iterator $elementIter;
      private int $state;
      private boolean $hasNext;
      private boolean $nextDefined;
      private T $next;

      private $YielderFilter() {
        super();
      }

      public java.util.Iterator<T> iterator() {
        if ($state == 0) {
          $state = 1;
          return this;
        } else return new $YielderFilter();
      }

      public boolean hasNext() {
        if (!$nextDefined) {
          $hasNext = getNext();
          $nextDefined = true;
        }
        return $hasNext;
      }

      public T next() {
        if (!hasNext()) {
          throw new java.util.NoSuchElementException();
        }
        $nextDefined = false;
        return $next;
      }

      public void remove() {
        throw new java.lang.UnsupportedOperationException();
      }

      public void close() {
        $state = 3;
      }

      private boolean getNext() {
        while (true) switch ($state) {
        case 0: 
          $state = 1;
        case 1: 
          $elementIter = list.iterator();
        case 2: 
          if (!$elementIter.hasNext()) {
            $state = 3;
            continue;
          }
          element = (T)$elementIter.next();
          if (!(filter.apply(element))) {
            $state = 2;
            continue;
          }
          $next = element;
          $state = 2;
          return true;
        case 3: 
        default: 
          return false;
        }
      }
    }
    return new $YielderFilter();
  }

  @java.lang.SuppressWarnings("all")
  public static <S, T>Iterable<T> map(final Iterable<S> list, final Function1<S, T> mapping) {
    class $YielderMap implements java.util.Iterator<T>, java.lang.Iterable<T>, java.io.Closeable {
      private S element;
      @java.lang.SuppressWarnings("all")
      private java.util.Iterator $elementIter;
      private int $state;
      private boolean $hasNext;
      private boolean $nextDefined;
      private T $next;

      private $YielderMap() {
        super();
      }

      public java.util.Iterator<T> iterator() {
        if ($state == 0) {
          $state = 1;
          return this;
        } else return new $YielderMap();
      }

      public boolean hasNext() {
        if (!$nextDefined) {
          $hasNext = getNext();
          $nextDefined = true;
        }
        return $hasNext;
      }

      public T next() {
        if (!hasNext()) {
          throw new java.util.NoSuchElementException();
        }
        $nextDefined = false;
        return $next;
      }

      public void remove() {
        throw new java.lang.UnsupportedOperationException();
      }

      public void close() {
        $state = 3;
      }

      private boolean getNext() {
        while (true) switch ($state) {
        case 0: 
          $state = 1;
        case 1: 
          $elementIter = list.iterator();
        case 2: 
          if (!$elementIter.hasNext()) {
            $state = 3;
            continue;
          }
          element = (S)$elementIter.next();
          $next = mapping.apply(element);
          $state = 2;
          return true;
        case 3: 
        default: 
          return false;
        }
      }
    }
    return new $YielderMap();
  }
	
  public static <T>Iterable<T> toList(final T[] array) {
    return Arrays.asList(array);
  }
	
  public static <T>void print(final Iterable<T> list, final char delimiter) {
    StringBuilder sb = new StringBuilder();
    for (T element : list) {
      sb.append(element.toString()).append(delimiter);
    }
    System.out.println(sb.length() > 0 ? sb.substring(0, sb.length() - 1) : "");
  }
}
```

## Small print

You may pass functions to other functions, creating higher order functions and monads. Furthermore closures are possible, just prefix a function's argument name with an underscore (_) to specify, as seen in the example above.