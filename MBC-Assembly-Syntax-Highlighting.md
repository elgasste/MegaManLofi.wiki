## Overview

It's never fun to write code without syntax highlighting. As such, I took a shot at making a Visual Studio Code extension that does just that for MBC Assembly code (I haven't tried to make a Visual Studio extension yet, because the process is different and seems to be much more difficult). After installing this extension, MBC ASM code should look something like this (I'm using VS Code 1.76.2 in dark mode):

![2023-03-19_16-52-08](https://user-images.githubusercontent.com/2153171/226208288-1257b00f-d8f9-466e-a1c3-31305d9b1aa2.png)

## How To Get Visual Studio Code

It's free! Just go here: https://code.visualstudio.com/

## Installation

There are five simple steps to install this extension:

1) Download `Tools/mbcasm_syntax.zip` from this repo.
2) Unzip that file into the folder `C:\Users\<you>\.vscode\extensions`.
3) Open Visual Studio Code and type `ctrl` + `shift` + `p` to open the command palette.
4) Type "install extension from location" and press enter.
5) Navigate to `C:\Users\<you>\.vscode\extensions\mbcasm` and click "Select Folder".

Now your MBC Assembly files should be good to go!