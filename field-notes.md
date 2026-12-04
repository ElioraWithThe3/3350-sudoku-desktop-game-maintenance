# Sudoku App Maintenance Field Notes

## Getting the System Running (Field Notes + Reflection)

### Java version : **21**

- The first time I ran the app, I encountered a build for the ModelProject saying the java version wasn't compatible. I checked the Java version using `mvn -v` and saw that it was *17*. So I installed the Microsoft OpenJDK 21 and tried to build the project up again but it still failed. I checked the version again and saw that it was still *17*. I went online to search for what could possibly cause that and realized that the evnvironment variable for `JAVA_HOME` had to be set for both `Admin` and `System` Variables. Finally, that problem was resolved but I encountered another error about `org.jooq.jooq-codegen-maven`.
  

### IDE : **VScode** & OS : **Windows 11**

- I cloned my repo and opened the project in `VScode`. I ran the program using the terminal and the command `mvn install` as stated in the `README` provided by the creators. I use a Windows 11 PC and therefore that was the OS used to run the project.
  

### Other Build Errors & Solution Found

- As stated earlier, after figuring out the version incompatibility issue, the build failed once again because of the dependency `org.jooq.jooq-codegen-maven`. The build error directed me to `DefaultCatalog.java` in the `sudokujdbc.jooq.generated/` package. In that file, **lines 47 - 53** stated how the required runtime version may cause the build to fail, and suggested turning it off. I went ahead to search on how to do that and saw that I could add the `jooqVersionReference tag` in a `generate tag` just as the last line from the comment in `DefaultCatalog.java` hinted in `JdbcDao`'s `pom.xml`. Knowing that this wouldn't affect any code in the project, I inserted the following inside the plugin configuration for `org.jooq.jooq-codegen-maven`:

``` xml
<generate>
    <jooqVersionReference>false</jooqVersionReference>
</generate>
```

- And once again I tried to build the project and it failed. And again I checked for what could cause the `org.jooq` dependency to fail at runtime. One major thing I saw was **a missing version tag**. Going back to `DefaultCatalog.java`, I noticed the required version was set to `version 3.21`. So I tried inserting the version tag as follows:

```xml
<version>3.21.10</version>
```

This did not solve the problem, but I finally got the right version to use when this line was display as part of the error:
  
```bash
Suppressed: org.jooq.exception.DataAccessException: SQL [drop table if exists ]; [SQLITE_ERROR] SQL error or missing database (incomplete input)
    at org.jooq_3.19.9.SQLITE.debug(Unknown Source)
```

So, I replaced the version with **3.19.9** and the project finally got to the end of the build, with all tests passing and a very much successful build.
  

## Understanding the System in My Own Words

- This project creates the typical Sudoku game with similar rules on gameplay. Its major features are:
  
1. **Game Saving and Loading** to and from a destination of choice (either a database or a file). If the project is later modified to allow users login, this provides the users who don't want to probably save their info in a database that can be accessed by others with a different option. Also, if a user has the right app for viewing the saved file, they could save their game play on their device and look at it without having to open the app an load from database.
   
2. **Difficulty Levels** are available as options for users to pick like the typical Sudoku game.
   
3. **English to Polish Language Switching** is provided for convenience of users who may not understand the English languag but the Polish language. As stated by the author in the `README` file, future work might include supporting more languages which can bridge any language barrier for users and just make the game more comfortable and enjoyable. 

- The UI for this project is quite simple enough for users to navigate and understand. A user can **click on buttons** and expect them to do what the label says. The main Sudoku board acts **like a text box** which the user can click on and input the number they want. If a user mistakenly types in a non-numerical input, the game doesn't crash and the **non-numerical input isn't displayed** either.

