## Version History

| **Version** | **Date**   | **Description**                                            | **Responsable** |
| -----       | -----      | -----                                                      | -----           |
| 0.1         | 24/08/2018 | Create template of document                           | Adailson Santos  |
| 0.2         | 26/08/2018 | Started comments information                            | Adailson Santos  |
| 0.2         | 26/08/2018 | Finish comments information                            | Adailson Santos  |

## Basic Rules
### Indentation
The indentation is the first programming techniques, it is useful for organization of the code. In Java language is possible not using indentation without problems compilation, but the team will use the indentation in all java files and lines code.

Each spacing is made with 1 tab click or 4 spaceback clicks.

For illustrate, seen bellow the bad example and good example:
```java
/* Bad example */
if (this.condition <= 0) {
this.crashCar();
} else if (this.condition <= 2) {
this.status("Your engine is getting old!");
if (getBoolean("Replace?")) {
this.replacePart();
this.status("Engine replaced!");
}
} else {
this.status("You'll need a new engine in " + this.condition + " years.");
}
```
```java
/* Good example */
if (this.condition <= 0) {
    this.crashCar();
    } else if (this.condition <= 2) {
        this.status("Your engine is getting old!");
    if (getBoolean("Replace?")) {
        this.replacePart();
        this.status("Engine replaced!");
    } else {
        this.status("You'll need a new engine in " + this.condition + " years.");
    }
}
```
### Comments
The comments is important for describe the representation of key term, this description is necessary for the developers because some businesses rule are easily understood when explain jointly the code.

For automatize and pattern the comments format we will use Javadoc in the project from Eclipse IDE. 
This tool is generator of documentation from the source code.

#### Classes

There are a strategy for will write the comment easily with the Eclipse IDE. This mechanism generate the comments patter and leaves open to describe the specific comments.

In first line of comments, there are the description of the class and your representation. The second line must inform the author of the code refatoring. The third line must inform the number of version.

Seen bellow the bad example and good example:
```java
/* Bad example */
// This is a Main class for initialize the game 
public class Main {
    // Class body
}
```
```java
/* Good example */
/**
 * This is a Main class for initialize the game 
 * @author adailson
 * @version 1.0
 */
public class Main {
    // Class body
}
```
#### Constructors
For the constructors is necessary also the pattern Javadoc how show in examples. In first line of comments is necessary explain the goal of constructor, in second line of comments must have the params.

```java
/* Bad example */
//This constructor initialize the object with the values in method body for create a score with params
public Score(int x, int y) {
	//method body;
}
```
```java
/* Good example */
/**
 * This constructor initialize the object with the values in method body for create a score with params
 * @param x
 * @param y
 */
public Score(int x, int y) {
	//method body;
}
```

#### Methods
In the same line of reasoning, the methods must have the comment in pattern Javadoc.

The first line of comment must describe how the function of the method. The second line of comment must inform the params of the method.
```java
/* Bad example */
// This is the main method for execute the game
public static void main(String[] args) {
    // Method body
}
```
```java
/* Good example */
/**
 * This is the main method for execute the game
 * @param args
 */
public static void main(String[] args) {
    // Method body
}
```
#### Variables
The variables must also use the Javadoc pattern. So, the comment body will must have the type of variable and your representation.

```java
/* Bad example */
// Int number for count the quantity of scores 
private int count = 0;
```
```java
/* Good example */
/**
 *Int number for count the quantity of scores 
 */
private int count = 0;
```

#### Constants

The constats must also use the Javadoc pattern. So, the comment body will must have the type of variable and your representation.

```java
/* Bad example */
// Int number for count the quantity of scores 
private static final int initialChances = 3; 
```
```java
/* Good example */
/**
 * Initially the player will have three lifes
 */
private static final int initialChances = 3;
```

### Significative names
#### Classes
#### Methods
#### Variables
#### Constants

### Java Style Guide
#### Declarations
#### Types
#### Objects
#### Arrays
#### Variables
#### Constants

### Condicionals
#### If, If-Else
The instructions class if-else must posses the following form:
```java
/* Bad Example */
if (condition)
    Statement;
```

```java
/* Good  Example */
/*
 * Note: the declaration if always utilize keys, {}.
/*
if (condition) {
    statements;
} else {
    statements;
}
```
```java
if (condition) {
    statements;
} else if (condition) {
    statements;
} else {
    statements;
}
```
### Loops
#### For
#### While
#### Do-While
#### Switch
#### Arithmetic expressions

### Declarations