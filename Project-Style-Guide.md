## Version History

| **Version** | **Date**   | **Description**                                            | **Responsable** |
| -----       | -----      | -----                                                      | -----           |
| 0.1         | 24/08/2018 | Create template of document                           | Adailson Santos  |
| 0.2         | 26/08/2018 | Started comments information                            | Adailson Santos  |
| 0.2         | 26/08/2018 | Finish comments information                            | Adailson Santos  |
| 0.3         | 28/08/2018 | Describing declarations in Java                       | Isaac Borges |

## Basic Rules
### Indentation Style
The indentation style is the first programming techniques, it is useful for organization of the code. In Java language is possible not using indentation without problems compilation, but the team will use the indentation in all java files and lines code.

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
    } 
    else if (this.condition <= 2) {
        this.status("Your engine is getting old!");
        if (getBoolean("Replace?")) {
            this.replacePart();
            this.status("Engine replaced!");
        } 
        else {
            this.status("You'll need a new engine in " + this.condition + " years.");
    }
}
else{
    //Nothing to do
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

#### Packages
Package names are all tiny, with consecutive words simply concatenated together without being underlined. For example, com.example.deepspace, not com.example.deepSpace or com.example.deep_space.

#### Classes
Class names are written in UpperCamelCase.
They are represented as nouns or noun phrases. For example, Character or NameExample. Interface names can also be nouns or noun phrases, but sometimes they can be adjectives or adjective phrases. For example, Readable.
There are no specific rules or well-established conventions for naming annotation types.
The test classes are named with the name of the class they are not testing and ending with Test. For example HashTest or HashIntegrationTest.

#### Methods
The method names are written in lowerCamelCase.
They are represented as verbs or verbal phrases. For example, stop or sendMessage.

#### Variables
* Local variables are written in lowerCamelCase
* The type variable is named with the following style:
 A single capital letter, optionally followed by a single number. For example, O, V, N, I5.

#### Constants
Constant names use CONSTANT_CASE: all uppercase letters, with each word separated by a single underscore.

### Java Style Guide
#### Declarations
#### Primitive Types

* Only one declaration per line;
* There are eight primitives data types in Java:

![](https://github.com/isaacborges/Reader/blob/master/primitivetypejava.png)

#### Objects

* Only one declaration per line;
* The declaration must follow the rules:
1. Declaration: The code set in bold are all variable declarations that associate a variable name with an object type.
2. Instantiation: The new keyword is a Java operator that creates the object.
3. Initialization: The new operator is followed by a call to a constructor, which initializes the new object.

Example:
```java
Point originOne = new Point(23, 94);
```

#### Arrays

* Only one declaration per line;

```java
/*good example*/
double[] finalGrade;

/*bad example*/
double finalGrade[];
```

#### Variables

* Only one variable per declaration;
* Local variables are not habitually declared at the start of their containing block or block-like construct. Instead, local variables are declared close to the point they are first used (within reason), to minimize their scope. Local variable declarations typically have initializers, or are initialized immediately after declaration.

Every variable declaration (field or local) declares only one variable:

```java
/*good example*/
double temperature;
double precipitation;

/*bad example*/
double temperature, precipitation;
```

#### Constants

* Only one constant per declaration;
* Constant names use CONSTANT_CASE: all uppercase letters, with each word separated from the next by a single underscore.

```java
/*good example*/
static final int DAYS_AT_WORK = 5;

/*bad example*/
static final int daysAtWork = 5;
```

### Condicionals
#### If, If-Else
The instructions class if-else must posses the following form:
```java
/* Bad Example */
if (condition)
    Statement;
```

Note: the declaration if always utilize keys, {}.

```java
/* Good  Example */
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
A "for" declaration must follow this form:

```java
/* Bad Example */
for (int i=0;i<10;i++) {
  /*instructions*/
}
```
Utilize a space when you are going to initialize or make comparisons. Example:
```java
/* Good Example */
for (int i = 0; i < 10; i += 2) {
  /*instructions*/
}
```
#### While
A "while" instruction must possess the following form:

```java
/* Bad Example */
while (var<100){
    var++;
}
```
```java
/* Good */
while (var < 100) {
    var++;
}
```
#### Do-While
A "do-while" must possess the following form:

```java
/* Bad Example */
do {
    instructions;
}while(condition); 
```
```java
/* Good Example */ 
do {
    instructions;
} while (condition); 
```
#### Switch

A "switch" declaration must possess the following form:

```java
/* Bad Example */
switch (condition){
    case ABC:
    statements;
    /* Enters the case */
    
    case DEF:
        statements;
        break;
    
    case XYZ:
        statements;
        break;
    
    default:
        statements;
        break;}
```
```java
/* Good Example */
switch (condition) {
    case ABC:
        statements;
        break;
    
    case DEF:
        statements;
        break;
    
    case XYZ:
        statements;
        break;
    
    default:
        statements;
        break;
}
```
#### Arithmetic expressions
It's followed and example of break in a arithmetic expression. Example:
```java
float longName1 = longName2 * (longName3 + longName4 - longName5) + 4 * longname6;
```