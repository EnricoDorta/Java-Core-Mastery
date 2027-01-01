# Java 21 exercises

Java 21 exercises written while studying for the IT diploma (iScuola, June 2027) and preparing for the Oracle OCP Java SE 21 Developer exam (1Z0-830).

## Organization

Each exercise lives in its own folder under `exercises/`, named `NN-short-topic`.

Each exercise folder contains only code written by Enrico.

## Index

| # | Topic | Date | What it shows |
| --- | --- | --- | --- |
| [01](exercises/01-methods-parameters-returns/) | Methods, parameters and return values | 2026-04-14 | `valutaLancio` takes weight, fuel, and a systems flag. It prints a message for each failed check and returns 1 if launch is allowed, otherwise 0. |

## How to run

Needs a Java 21 JDK. From the repository root:

```bash
cd exercises/01-methods-parameters-returns
javac -d out src/module-info.java src/mars/mission/control/MarsControl.java
java --module-path out --module java.core.mastery/mars.mission.control.MarsControl
```

With the values in `main` (`1000`, `600`, `true`), the program prints `Tutti i parametri nominali. Autorizzazione al lancio concessa` and `Esito missione: 1`.

## Next

New exercises are added weekly as I study.

## Links

X: [@dorta_enrico](https://x.com/dorta_enrico)

## License

MIT
