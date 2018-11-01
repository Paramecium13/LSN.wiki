# Intro
This tutorial is aimed at people with little programing experience. However, I recommend that you try some online tutorials for other languages to help learn about concepts common to all or many programming languages.

***
_**Glossary Definition:** This is a glossary definition! It defines a common term. Some terms may have multiple glossary definitions in this tutorial, with the ones shown earlier being simpler and the ones shown later being more advanced._
***

#Part 0: Hello LSN!
Let's get started by looking at some code.
### Our First Code

    fn MyFunction()
    {
        say "Hello World!";
    }

We're going to examine this code piece by piece. The word `fn` means that we're defining a _**function**_.
***
_**Function:** Contains code that can be run._
***
`MyFunction` is the name of the function we're making. We can use this name elsewhere to refer to our function. A name cannot contain any spaces, start with a digit, or be the same as the name of another function. We need to write the `()` because it's a function. The `{` signifies the start of our function's code and the `}` signifies it's end.

The line `say "Hello World!";` is a _**statement**_ tells the game to show the message 'Hello World' to the player.
***
_**Statement:** A piece of code that tells the game to do something. There are a lot of different types of statements._
***
The fact that this is a _say_ statement (and not some other kind of statement) is indicated by the word `Say`. `"Hello World"` is the _**string**_ that we want to be shown.
***
_**String:** Some text. To write a string, enclose the text in double quotes._
***
The `;` symbol signifies the end of the statement. It's useful because when you are writing a long statement, you can write it in multiple lines--LSN doesn't care about lines, you could even write your whole file in one line if you want to.

Now let's write some code to have a character greet the player by name.
### Our Second Code

    fn Greet(playerName : string, characterName : string)
    {
        let greeting = "Hello " + playerName + "!";
        say greeting as characterName;
    }
    
    // This is a comment, it's ignored by LSN.
    fn MyFunction()
    {
        Greet("Paramecium13","King Rex");
    }

Wow; there's a lot of new stuff in there. First, there's now some code between the parenthesis. This is where we list the function's **_parameters_**. This function has two parameters, `playerName : string` and `characterName : string`, which are separated by a comma (NOT a coma). The first part of the parameter is its name, which is how we refer to it in the function. Next comes a colon, which separates the name from the type.
***
_**Parameter:** ..._
***
The last piece of the parameter definition is the name of its **_type_**. LSN is a statically typed language. That means that the reifier needs to know the type of every value, parameter, and anything else that has a type (a bunch of other things we'll discuss later). It needs this information so it can make sure we don't make certain kinds of mistakes, like trying to divide by a string.
***
_**Type:** ..._
***
Both of these parameters are of type string (The string we used in our first example was a string literal...).