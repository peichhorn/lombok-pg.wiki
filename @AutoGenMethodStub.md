# @AutoGenMethodStub

# - WORK IN PROGRESS - (Initial copy of old documentation)

## Overview

With this annotation you can avoid cluttering your code with empty methods that an interface forces you to implement. Just implement the ones you need and lombok will create empty stubs for the rest.
If you prefer an `java.lang.UnsupportedOperationException` being thrown rather than the default value being returned, use: `@AutoGenMethodStub(throwException = true)`.

## Usage

### With Lombok

``` java
import lombok.AutoGenMethodStub;

import java.awt.event.MouseEvent;
import java.awt.event.MouseListener;

@AutoGenMethodStub
class AutoGenMethodStubExample implements MouseListener {
  public void mouseExited(MouseEvent e) {
    // defined
  }
}

@AutoGenMethodStub(throwException=true)
class AutoGenMethodStubThrowExceptionExample implements MouseListener {
  public void mouseExited(MouseEvent e) {
    // defined
  }
}
```

### Vanilla Java

``` java
import java.awt.event.MouseEvent;
import java.awt.event.MouseListener;

class AutoGenMethodStubExample implements MouseListener {
  public void mouseExited(MouseEvent e) {
    // defined
  }

  public void mouseEntered(java.awt.event.MouseEvent arg1) {
  }

  public void mouseReleased(java.awt.event.MouseEvent arg1) {
  }

  public void mousePressed(java.awt.event.MouseEvent arg1) {
  }

  public void mouseClicked(java.awt.event.MouseEvent arg1) {
  }
}

class AutoGenMethodStubThrowExceptionExample implements MouseListener {
  public void mouseExited(MouseEvent e) {
    // defined
  }

  public void mouseEntered(java.awt.event.MouseEvent arg1) {
    throw new java.lang.UnsupportedOperationException("This method is not implemented yet.");
  }

  public void mouseReleased(java.awt.event.MouseEvent arg1) {
    throw new java.lang.UnsupportedOperationException("This method is not implemented yet.");
  }

  public void mousePressed(java.awt.event.MouseEvent arg1) {
    throw new java.lang.UnsupportedOperationException("This method is not implemented yet.");
  }

  public void mouseClicked(java.awt.event.MouseEvent arg1) {
    throw new java.lang.UnsupportedOperationException("This method is not implemented yet.");
  }
}
```