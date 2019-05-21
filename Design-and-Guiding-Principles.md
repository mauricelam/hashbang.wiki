Hashbang is designed to make creating Python 3 scripts quick and easy. It is targeted towards small scripts, work that would be otherwise done with a shell script, or scripts that is just complex enough to take advantage of Python's code readability.

## Simplicity
Hashbang aims to provide the simplest API to create a command line interface. It chooses to use Python3's native method signature so that users do not have to memorize another set of APIs when writing the scripts. Creating a program using Hashbang should feel like writing just another Python3 program, which just happens to be invokable from command line.

## Transparency
Hashbang aims to be transparent on the program itself. That is, when a function decorated with Hashbang's decorator is called directly in Python, it should behave the same way as the undecorated function. This allows these programs to be composable directly in Python – one Hashbang script and import another and directly call its methods, using native Python syntax, without having to go through the command line, calling subprocess etc.

Additionally, the transparency maximizes the programmer's familiarity with the behavior and allows them to accurately predict the behavior of Hashbang before even using it.

## Minimalism
Hashbang tries to be focused on a small part of your program, and leaves the rest up to you. It does not try to dictate which framework you should use, nor does it try to be a framework. It is a utility with which you can build scripts with, and you, as the programmer, are free to design the architecture that works best for you.