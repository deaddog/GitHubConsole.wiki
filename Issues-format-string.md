#Issues format string
The issues format string allows you to specify the output format of issues when printed in the console. This page describes the details of the format.

##[Specifying format](#set-format)
**The format string can be specified by setting it in a configuration file**

The `issues.format` key in configuration files is used to specify the format for any future calls to the issues command.
The format can be specified in a configuration file using either of the following commands:

    github config --set issues.format <format>
    github config --global --set issues.format <format>

**...or  by passing it as an argument to the issues command**

The `--format` (or `-f`) parameter will set the issues format for a single execution of the issues command.
The format is specified as below:

    github issues --format <format> [other parameters]

> **Note for PowerShell** The format for the issues format string, as described below, uses $-characters for variables/placeholders. PowerShell uses the same construct and will see this as its own variables. Using **$title** as format and listing issues in PowerShell like this:
```
github issues --format $title
```
Will (typically) result in empty lines, as PowerShell is replacing $title with the value of its $title variable (which typically is empty).
To avoid this you must escape your format:
```
github issues --format '$title'
```
Note that " will not work when escaping a format as PowerShell will still replace variables within that string. The behaviour is similar to PHP.

##[Format elements](#elements)
The format for listing issues is implemented using the [FormattedPrinter](https://github.com/deaddog/CommandLineParsing/blob/master/FormattedPrinter.cs).
As this type is not well described all information is listed below.

> Note that `\` is **always** used to escape a character. Thus `\\` is required to write a single \ character.
Any character can be specified by escaping it.
As the elements below all rely on the use of special characters, escaping might come in handy.

###[Variables](#variables)
Variables are represented as `$variable` and they are replaced using the definitions below:
* `$number`: The issue number
* `$assignee`: The username of the user currently assigned to the issue
* `$title`: The issues title
* `$description`: The issues description
* `$label`: The name of a label - only valid in the context of a @labels function (see [functions](#functions))

###[Padding](#padding)
Padding can be applied to variables to align the output. Padding can be applied to the left or right side of a variable, or both - centering the value. Padding is added by appending or prepending a variable name with `+`. 
> *Example* Printing issue numbers with more than 100 issues the following applies to issue 2:
```
$number = '2'
$+number = '  2'
$number+ = '2  '
$+number+ = ' 2 '
```
The following variables support padding:
* `$number`, `$assignee`

###[Coloring](#coloring)
Coloring can be specified for parts of the format. The color `color` is applied to `text` using following syntax: `[<color>:<text>]`.
If the text that is colored contains a single variable `auto` can be specified for color.
This is supported for these variables:
* `[auto:$number]`: The string is printed in yellow for open issues and red for closed issues.
* `[auto:$assignee]`: The string is printed in dark cyan if the user is assigned to the issue, otherwise cyan is used.
* `[auto:$label]`: The color of the label (on GitHub.com) is approximated in the console.

###[Conditionals](#conditionals)
Using the syntax `?condition{<format>}` the format string is only printed if the condition holds.
The following conditions are supported:
* `?labels{<format>}`: The issue must have labels
* `?assignee{<format>}`: The issue must have an assignee
* `?open{<format>}`: The issue must be open
* `?closed{<format>}`: The issue must be closed
* `?mine{<format>}`: The issue is assigned to the user
* `?description{<format>}`: The issue has a description

###[Functions](#functions)
Using the syntax `@function{[arg1[@ arg2...]]}` a function can be executed with a set of arguments.
Currently only one function is supported: The `@labels` function.
It lists the labels for the issue.
The first argument is the format used for each label - all of the above applies to this format.
The remaining arguments (0, 1 or 2) specify strings that are placed between the labels:
```
?labels{$label}  prints 'bug feature duplicate'
?labels{$label@ and }  prints 'bug and feature and duplicate'
?labels{$label@, @ and }  prints 'bug, feature and duplicate'
```