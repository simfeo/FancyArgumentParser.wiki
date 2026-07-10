# Step 1: get library

First of all clone repository to your local disk.

You can get library via git way:
* open terminal
* navigate to desired location with **cd** command
* then use "**git clone https://github.com/simfeo/FancyArgumentParser.git**"

Alternatively you can download zip line with source code by <a href="https://github.com/simfeo/FancyArgumentParser/archive/refs/heads/main.zip">this link</a>. Unpack zip file to desired location.

If you putted library under your projects root "argparse.h" file of library will be visible for search. Otherwise don't forget to add library location to "includes search paths" according to you build system rules.

After that you can finally use library.


# Step 2 : checking library is visible for your project

First of all add library to your cpp source file. It should look something like

`#include "ArgParse/argparse.h"` or `#include <argparse.h>` depending to where you put file and where build system searches includes.

If build succeed after that then you can go to next step. If not then you should fix errors related with includes.

# Step 3: using the library

First of all you should create instance of argument parser object:
```C++
auto parser = argparse::ArgumentParser("Program name").SetDescription("Description of program");
```
After that you can add some arguments though `AddArgument` and `argparse::CreateNamedArgument()` or `argparse::CreatePositionalArgument`. For example:
```C++
// required argument of type int with name "numbers" and 1 or more arguments count
parser.AddArgument(argparse::CreateNamedArgument().SetLongName("numbers").SetAnyNumberOfArgumentsButAtLeastOne().SetType(argparse::ArgTypeCast::e_int));
// non required argument of type int with name "some_boring_long_name" and 1 or more arguments count and custom help
parser.AddArgument(argparse::CreateNamedArgument()
    .SetLongName("some_boring_long_name")
    .SetAnyNumberOfArgumentsButAtLeastOne()
    .SetType(argparse::ArgTypeCast::e_int)
    .SetHelp("some_boring_long_name description with some important information for user.")
    .SetRequired(false));
```

There are three interchangeable ways to describe an argument — pick whichever
reads best for you:

1. **Fluent setters** (shown above): `CreateNamedArgument().SetLongName(...).SetType(...)`.
2. **Positional factory arguments**: `CreateNamedArgument("n", "numbers", nargs, type, required, help)`.
3. **Keyword style (C++20)**: pass an aggregate spec with designated
   initializers — reads like Python's `add_argument(type=..., required=...)`.
   You name only the fields you need; the rest take their defaults:

```C++
// Same two arguments as above, C++20 keyword style
parser.AddArgument(argparse::CreateNamedArgument({
    .longName = "numbers",
    .nargs    = argparse::kFromOneToInfiniteArgCount,
    .type     = argparse::ArgTypeCast::e_int}));
parser.AddArgument(argparse::CreateNamedArgument({
    .longName = "some_boring_long_name",
    .nargs    = argparse::kFromOneToInfiniteArgCount,
    .type     = argparse::ArgTypeCast::e_int,
    .required = false,
    .help     = "some_boring_long_name description with some important information for user."}));
```

The spec structs are `NamedArgSpec` (fields: `shortName, longName, nargs, type,
required, help`) and `PositionalArgSpec` (`name, nargs, type, required, help`).
Options not covered by the struct — `SetChoices`, `SetDefault` — are chained on
the returned argument, e.g. `CreateNamedArgument({...}).SetDefault(1)`.
Designated initializers require C++20; the same structs also work with plain
aggregate initialization in earlier standards.

When you've putted all desired arguments, you can pass command line arguments to parser. As result you'll get instance of **argparse::ArgumentsObject**. The instance can indicate error's if parsing failed. Or you can access to parsed arguments if parsing was successful.

```C++
// pass argc and argv to parser
auto obj = parser.ParseArgs(argc, argv);
// check is prsing was successful
if (obj.IsArgValid())
{
    // retrieving argument with name "numbers" 
    auto arg = obj.GetArg("numbers");
    // checking is argument exist is redundant here, cause argument is required
    if (arg.GetArgumentExists())
    {
        // iterating though input
        for (auto& el : arg.GetAsVecInt())
        {
            std::cout << el << std::endl;
        }
    }
}
else
{
    // 80 is length of you terminal
    std::string help = parser.GetHelp(80);
    std::cout << help << std::endl;
}
```
This example will print following help in console in case if parsing was failed:
```
Program name -n,--numbers [n ...] [-s,--some_boring_long_name [s ...] ] -h,--help
Description of program

optional arguments:

-n,--numbers            Type: INT. Args count: at least one.
-s,--some_boring_long_name
                        some_boring_long_name description with some important information
                        for user. Type: INT. Args count: at least one.
-h,--help               Show help!
```

# Notes:

**argparse::ArgumentParser::AddArgument** function can throw error which indicates wrong formed argument. You don't need to use try/catch block here. Just run the program and edit mistakes using exceptions string tips.

For more details please use <a href="https://github.com/simfeo/FancyArgumentParser/wiki/Classes-description">Classes overview</a>, <a href="https://github.com/simfeo/FancyArgumentParser/wiki/Examples">examples</a> and <a href="https://github.com/simfeo/FancyArgumentParser/wiki/Documentation.zip">Doxygen documentation</a>