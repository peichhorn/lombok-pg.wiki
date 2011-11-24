# @FluentSetter

# - WORK IN PROGRESS - (Initial copy of old documentation)

## Overview

## Usage

### With Lombok

``` java
import lombok.FluentSetter;

public class FluentSetterExample<T> {
  @FluentSetter
  private String s;
}
```

### Vanilla Java

``` java
public class FluentSetterExample<T> {
  private String s;
  
  public FluentSetterExample<T> s(final String s) {
    this.s = s;
    return this;
  }
}
```