# Small_Clock

A small desktop clock in Java Swing. It shows the current time, day of the week and date, updated every second.

```
 11:42:07 PM
  Saturday
December 12, 2026
```

## Run it

Needs a JDK (8 or newer).

```bash
javac -d out src/*.java
java -cp out Main
```

## How it works

- `Main` creates the window on the Swing event thread.
- `myFrame` formats the time with `SimpleDateFormat` (`hh:mm:ss a`, `EEEE`, `MMMMM dd, yyyy`) and refreshes three labels from a `javax.swing.Timer` that fires once a second.
