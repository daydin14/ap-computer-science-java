# AP Computer Science Java

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![PowerPoint](https://img.shields.io/badge/Microsoft_PowerPoint-B7472A?style=for-the-badge&logo=microsoft-powerpoint&logoColor=white)
![AP Computer Science 2015–2016](https://img.shields.io/badge/AP_Computer_Science-2015--2016-0A66C2?style=for-the-badge)
![Archived](https://img.shields.io/badge/status-archived-lightgrey?style=for-the-badge)

A collection of Java programming exercises, class projects, and course materials from my time in high school in the AP Computer Science course (2015-2016). This is a historical archive of independent assignments, not one application or a single buildable project.

## Contents

- [`code/`](code/) - Java source partially organized into exercises and project folders.
- [`power-points/`](power-points/) - chapter slide decks of related course material (`Ch01.pptx` through `Ch27.pptx`).

The code covers introductory programming and object-oriented topics such as arrays, strings, classes, methods, and simple algorithms. Larger examples include a Chomp game, a fraction class, a lipogram tool, a fortune teller, and a snack bar simulation. Some folders contain supporting images, sound files, or JAR libraries.

## Requirements

Install a JDK that provides `java`:

1. Download a JDK installer for your operating system.
2. Run the installer and follow its prompts. Enable the option to add Java to `PATH` if available.
3. Open a new terminal and verify the installation:

   ```sh
   java -version
   ```

The commands below were checked with OpenJDK 21. Compile from the paths shown so package names match the folders.

## Main projects

| Project | Description | Compile and run |
| --- | --- | --- |
| [Chomp](code/Chomp/) | Swing board game against a computer player, with `chomp.wav` for move sounds. | Does **not** compile on JDK 21. `CharMatrix.countInRow` compares a `char[]` with `' '`. Original sources were left unchanged. |
| [Fraction](code/Fraction/) | Fraction class with constructors, addition, multiplication, and a console test driver. | `cd code`<br>`javac Fraction/*.java`<br>`java Fraction.TestFractions` |
| [Liptogram Lab](code/Liptogram%20Lab/) | Swing lipogram tool that marks a chosen letter and lists matching words. Folder name keeps the original spelling. | Does **not** compile on JDK 21. `LipogramAnalyzer.java` is incomplete (`s2;`, `while (pos0 >= 0 &&)`). |
| [LiptogramLab](code/LiptogramLab/) | Second copy of the lipogram GUI, without `LipogramAnalyzer.java`. | Does **not** compile on JDK 21. `Lipogrammer` depends on the missing `LipogramAnalyzer` class. |
| [Fortune Teller](code/Fortune%20Teller/) | Swing fortune-teller window. Includes `EasySound.java` and `EasyClasses.jar`. | Compiles: `cd code`<br>`javac -d . "Fortune Teller/"*.java`<br>The folder has no `ding.wav`, so `java Fortune.FortuneTeller` prints `*** Cannot find ding.wav ***` and exits. `EasyClasses.jar` holds default-package helpers; the program uses the local `Fortune.EasySound` class. |
| [Snack Bar](code/SnackBarLab/) | Swing snack-bar simulation with three vending machines, `coin.gif`, and `snackbar.jar`. | From source: `cd code`<br>`javac SnackBarLab/*.java`<br>`cd SnackBarLab`<br>`java -cp .. SnackBarLab.SnackBar`<br>The included JAR is a default-package build: `cd code/SnackBarLab`<br>`java -jar snackbar.jar` |
| [Time](code/Time/) | `Time` class plus a console driver that compares two clock times. | `cd code`<br>`javac Time/*.java`<br>`java Time.TestTime` |
| [High](code/High/) | Console high-low guessing game. | `cd code`<br>`javac High/*.java`<br>`java High.HighLowGame` |
| [Representing Names](code/RepresentingNames/) | `Name` class with initials, length, and comparison helpers. | `cd code`<br>`javac RepresentingNames/*.java`<br>`java RepresentingNames.TestNames` |
| [Array Histogram Lab](code/ArrayHistogramLab/) | Console labs that collect words or scores and print a histogram. | `cd code`<br>`javac ArrayHistogramLab/*.java`<br>`java ArrayHistogramLab.arrayLab`<br>`java ArrayHistogramLab.printHistogram` |
| [Array](code/Array/) | Basic array copy, reverse, and fill exercise. | `cd code`<br>`javac Array/*.java`<br>`java Array.Basic` |
| [Array Object](code/ArrayObject/) | Array of simple name/age objects. | Compiles: `cd code`<br>`javac ArrayObject/*.java`<br>`java ArrayObject.ArrayObjectMain` prints two entries, then throws `NullPointerException` on empty slots. |
| [Sales and Quizzes](code/SalesAndQuizes/) | Console sales totals and quiz scoring. | `cd code`<br>`javac SalesAndQuizes/*.java`<br>`java SalesAndQuizes.Sales`<br>`java SalesAndQuizes.Quizes`<br>`java SalesAndQuizes.Quizes2` |
| [Strings](code/Strings/) | String length, search, reverse, vowel count, and replace exercises. | `cd code`<br>`javac Strings/*.java`<br>`java Strings.QuickBrownFox`<br>`java Strings.Sentence`<br>`java Strings.ReplaceWords` |
| [Chapter 8 Exercises](code/Chapter8Exercises/) | String exercises: names, credit-card digits, Social Security numbers, and removals. | Compiles: `cd code`<br>`javac Chapter8Exercises/*.java`<br>Example: `java Chapter8Exercises.CreditCard`<br>`Exercises` compiles, then throws `NullPointerException` in `removeDashes`. |
| [Chapter 9 Exercises](code/Chapter9Exercises/) | Short array exercise with a console `main`. | `cd code`<br>`javac Chapter9Exercises/*.java`<br>`java Chapter9Exercises.Exercise1` |
| [Pair](code/Pair.java) | Pair of `double` values with swap demonstrations. | `cd code`<br>`javac Pair.java`<br>`java Pair` |
| [Rectangle](code/Rectangle.java) | Rectangle length/width class with a console driver. | `cd code`<br>`javac Rectangle.java`<br>`java Rectangle` |
| [Extra Help](code/ExtraHelp/) | Karel the Robot stair-climber plus world images and `STAIRS.TXT`. | Does **not** compile on JDK 21. The sources need the `kareltherobot` library, which is not in this archive. |
| [Unorganized](code/Unorganized/) | Smaller drills: bottles of beer, calculator, rock-paper-scissors, star trees, and similar. | Most files compile from `code/Unorganized`, for example:<br>`javac BottlesOfBeer.java && java BottlesOfBeer`<br>`Beer.java` uses `package Unorganized`, so compile it from `code/`: `javac Unorganized/Beer.java && java Unorganized.Beer`<br>`StarTree.java` does **not** compile: `printStarTriangle` returns `void` and is passed to `println`. |

Interactive programs wait for keyboard input. GUI programs need a display.

## Notes

- Folder names reflect the original coursework and may include duplicates or inconsistent naming.
- The slide decks are retained as course reference materials; their chapter numbers do not necessarily correspond one-to-one with the source folders.
- Coursework that does not compile on a current JDK is kept as originally written.
