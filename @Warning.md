# @Warning

## Overview

Allows user created compile-time warnings.

## Example

### With Lombok

``` java
package test;

import lombok.Warning;

public class WarningExample {

	@Warning("See upstream issue #HHH-7476 for details")
	public void read() {
	}
}
```

### Vanilla Java

``` java
package test;

public class WarningExample {
	
	public void read() {
	}
}
```
creates warning in javac: `8:21 WARNING in method test.WarningExample.read(): "See upstream issue #HHH-7476 for details"`

## Behind the Scenes

Lombok simply generates a warning.

## Configuration

Nothing to configure yet.

***