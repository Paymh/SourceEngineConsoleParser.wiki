# Overview

This repository provides an easily extensible Source Engine console parser capable of reading all output from the in-game console and sending commands to the game. At the time of writing there are three example extensions:

1.  An example extension to show the basic usage to create your own (Extensions\ParserExtended.cs)
2.  An auto-spectate extension (Extensions\AutoSpec.cs) that will automatically send you spectate when the console outputs spec; useful for pugs where spec is called and you don't want to play medic
3. A silly extension that smiley binds every time you get a frag (Extensions\SmileyBinder.cs)

These extensions are aimed towards Team Fortress 2, but any Source Engine game will work such as Counter-Strike Global Offensive, Left 4 Dead etc and just scrape the surface of what is possible. I'll let you figure out some interesting uses for this, I've gotta keep some secrets :+1: 

# Usage

Basic usage is as follows, the arguments sent to the exe tell the program which cs files to compile (don't include the extension on the end it assumes .cs for all files). Please note, extensions should be placed in the running directory of the application. Eg. "SourceEngineConsoleParser.exe SmileyBinder AutoSpec" Would compile both the SmileyBinder and AutoSpec extensions and use both of them. If arguments aren't provided it writes the engine output to its own console. 