# @ReadLock and @WriteLock

## Overview

(Documentation pending)

## Example

### With Lombok

``` java
import lombok.ReadLock;
import lombok.Validate.NotEmpty;
import lombok.Validate.NotNull;
import lombok.WriteLock;

import java.util.HashMap;
import java.util.Map;

public class LockExample {
  private Map<String, String> dictionary = new HashMap<String, String>();
  
  @WriteLock("dictionaryLock")
  public void put(@NotEmpty String key, @NotNull String value) {
    dictionary.put(key, value);
  }

  @ReadLock("dictionaryLock")
  public String get(@NotEmpty String key) {
    return dictionary.get(key);
  }
}
```

### Vanilla Java

``` java
import java.util.Map;
import java.util.HashMap;

class LockPlain {
  private final java.util.concurrent.locks.ReadWriteLock dictionaryLock = new java.util.concurrent.locks.ReentrantReadWriteLock();
  private Map<String, String> dictionary = new HashMap<String, String>();

  public void put(final String key, final String value) {
    if (key == null) {
      throw new java.lang.NullPointerException(java.lang.String.format("The validated object '%s' (argument #%s) is null", "key", 1));
    }
    if (key.isEmpty()) {
      throw new java.lang.IllegalArgumentException(java.lang.String.format("The validated object '%s' (argument #%s) is empty", "key", 1));
    }
    if (value == null) {
      throw new java.lang.NullPointerException(java.lang.String.format("The validated object '%s' (argument #%s) is null", "value", 2));
    }
    this.dictionaryLock.writeLock().lock();
    try {
      dictionary.put(key, value);
    } finally {
      this.dictionaryLock.writeLock().unlock();
    }
  }

  public String get(final String key) {
    if (key == null) {
      throw new java.lang.NullPointerException(java.lang.String.format("The validated object '%s' (argument #%s) is null", "key", 1));
    }
    if (key.isEmpty()) {
      throw new java.lang.IllegalArgumentException(java.lang.String.format("The validated object '%s' (argument #%s) is empty", "key", 1));
    }
    this.dictionaryLock.readLock().lock();
    try {
      return dictionary.get(key);
    } finally {
      this.dictionaryLock.readLock().unlock();
    }
  }
}
```

## Behind the Scenes

(Documentation pending)

## Configuration

Nothing to configure yet.

***