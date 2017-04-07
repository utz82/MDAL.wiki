### Index

[Getting Started](#getting-started)

[Creating MDAL Configurations](#creating-mdal-configurations)
- [Syntax](#syntax)
- [Standard Commands](#standard-commands)
- [CFG File Structure](#cfg-file-structure)
- [Global Parameters](#global-parameters)
    - `BYTE_DIRECTIVE()`
    - `HEX_PREFIX()`
    - `MDAL_VERSION()`
    - `USE_SAMPLES`
    - `WORD_DIRECTIVE()`
- [`CFG_COMMANDS{}` - User Command Configuration](#cfg_commands---user-command-configuration)
    - command size
    - command name
    - default value
    - flags
- [Field Configuration](#field-configuration)
    - Condition Syntax
    - field size
    - requirements
    - composition
- [`CFG_SEQUENCE{}` - Sequence Configuration](#cfg_sequence---sequence-configuration)
    - `MAX_LENGTH()`
    - `USE_END()`
    - `USE_LABEL()`
    - `USE_LOOP()`
    - `USE_TRACKS()`
- [`CFG_BLOCK{}` - Data Block Configuration](#cfg_block---data-block-configuration)
    - `ID()`
    - `TYPE()`
    - `INIT_DEFAULTS`
    - `LABEL_PREFIX()`
    - `MAX_LENGTH()`
    - `USE_END()`
    - `REQUIRE_SEQ_BEGIN()`
    - `REQUIRE_BLK_BEGIN()`
- [`CFG_SAMPLES{}` - Sample Data Configuration](#cfg_samples---sample-data-configuration)




# Getting Started

## MDAL Workflow

This section explains how the MDAL compiler handles user input and converts it into assembly-language data statements.

Users provide input in form of an MDAL module through the use of [commands](#cfg_commands-command-configuration). Any statement in an MDAL module is considered a command. MDAL by itself does not provide any fixed commands, save for a very small set of [standard commands](#standard-commands). The set of commands that is available to the user is, for the most part, defined in the configuration file. The configuration file is thus the essential puzzle piece that is needed to have the MDAL compiler do anything meaningful.

A module consists of a number of different blocks, which closely mimic the structure of a tracker module. In essence, all blocks are user-defined sets of data. The first block in an MDAL module is always the header block, which specifies the configuration to be used, and may additionally set various global parameters, as defined by the configuration. This is usually followed by a sequence block, which contains an order list of data block pointers, thereby setting the general structure of the song. Furthermore, a number of data blocks may be present. Data blocks can be defined as patterns, fx tables, or other generic blocks.

Data blocks consist of one or more rows, which you can think of as single-note measures in terms of classical sheet music notation. Any command can only be used once per row. As an intermediate compilation step, the data input from commands used in data blocks is internally converted into data fields. The relation between commands and fields is again specified in the configuration. 

In the final compilation stage, an assembly listing is constructed from global parameters, the sequence, and the field data.



# Creating MDAL Configurations



## Syntax

- MDAL configuration keywords are always written in UPPERCASE.
- Each configuration statement must be on a seperate line.
- Each statement ends with a semicolon (`;`).
- Line breaks/newlines inside statements are forbidden.
- Any text following a double forward slash (`//`) is considered a comment. 
- Whitespace is generally ignored, but line breaks/newlines aren't.
- Configuration blocks are encased in curly braces (`{}`). Opening braces are on the same line as the block keyword, the closing brace is on a newline.
- Hex numbers are prefixed with `$`.
- Strings are enclosed in double quotes.
- Boolean values are indicated with `true|false`.


## Standard Commands

Standard commands are provided by MDAL iself. They are always available to the user, and cannot be customized through configurations.
The standard commands are:

- `CONFIG` - used to specify which configuration to use
- `:` - The block delimiter. Used to declare the start of a new block, and followed by the block name (:SEQUENCE is used to declare the sequence block).
- `.` - The "no-op" command. Used to specify a pattern or block row that does not change any values from the preceding row.



## CFG File Structure

<pre>
Global Statements
   MDAL_VERSION(<i>version_number</i>);
   TARGET_PLATFORM(<i>platform</i>);
   USE_SEQUENCE;
   USE_PATTERNS;
   USE_TABLES;
   USE_SAMPLES;
   WORD_DIRECTIVE(<i>directive</i>);
   BYTE_DIRECTIVE(<i>directive</i>);
   HEX_PREFIX(<i>prefix</i>);
   
CFG_COMMANDS {
   command_size(<i>command_name, default_value, [flags]</i>);
   ...
}
  
CFG_SEQUENCE {
   USE_END(<i>asm_statement</i>);
   USE_LOOP(<i>type, label_name</i>);
   USE_TRACKS(<i>amount</i>);
}
	
CFG_BLOCK {
   ID(<i>block_type_name</i>);
   TYPE(<i>base_type</i>);
   USE_END(<i>asm_statement</i>);
   MAX_LENGTH(<i>limit</i>
   INIT_DEFAULTS;
   
   field_size(<i>[requirements], composition</i>);
   ...
   REQUIRE_SEQ_BEGIN();
   REQUIRE_BLK_BEGIN();
}

CFG_BLOCK {
   ...
}

CFG_SAMPLES {
   ...todo
}
</pre>

**Note:** CFG blocks can be defined in arbitrary order. Global statements must be defined at the beginning of the file, however.


## Global Parameters

Global parameters are listed outside of any configuration blocks.

________________________________________________________________________________
`MDAL_VERSION()`

|            ||
|---         |---|
|Syntax:     |<pre>MDAL_VERSION(<i>version_number</i>);</pre>|
|Use:        |mandatory|
|            ||
|Function:   |Sets the minimum MDAL version that the compiler must support in order to use this configuration.|
________________________________________________________________________________
`TARGET_PLATFORM()`

|            ||
|---         |---|
|Syntax:     |<pre>MDAL_VERSION(<i>platform</i>);</pre>|
|Use:        |optional|
|            ||
|Function:   |Specify the intended target platform for this configuration. This parameter has no effect in|
|            |the reference compiler, but may be used by other implementations.
________________________________________________________________________________
`USE_SAMPLES`

|            ||
|---         |---|
|Syntax:     |`USE_SAMPLES;`|
|Use:        |optional|
|            ||
|Function:   |Enable generation of sample data.|
|            |This feature is not implemented yet.|
________________________________________________________________________________
`WORD_DIRECTIVE`

|            ||
|---         |---|
|Syntax:     |<pre>WORD_DIRECTIVE(<i>directive</i>);</pre>|
|Use:        |optional (defaults to "dw")|
|            ||
|Function:   |Specify the pseudo-opcode that will be used for word-sized assembly|
|            |data definitions.|
|            ||
|Example:    |`WORD_DIRECTIVE("dc.w");`|
________________________________________________________________________________
`BYTE_DIRECTIVE`

|            ||
|---         |---|
|Syntax:     |<pre>BYTE_DIRECTIVE(<i>directive</i>);`|
|Use:        |optional (defaults to "db")|
|            ||
|Function:   |Specify the pseudo-opcode that will be used for byte-sized assembly|
|            |data definitions.|
|            ||
|Example:    |`WORD_DIRECTIVE("dc.b");`|
________________________________________________________________________________
`HEX_PREFIX`

|            ||
|---         |---|
|Syntax:     |<pre>HEX_PREFIX(<i>prefix</i>);</pre>|
|Use:        |optional (defaults to "$")|
|            ||
|Function:   |Specify the prefix for hexadecimal numbers that will be used in the|
|            |assembly output.|
|            ||
|Example:    |`HEX_PREFIX("#");`|
________________________________________________________________________________



## `CFG_COMMANDS{}` - User Command Configuration

The commands configuration block contains one or more statements defining the 
MDAL commands that will be available to users.

Command statements have the following structure:

<pre><i>command_size(command_name, default_value, [flags]);</i></pre>

Example:   `WORD("A", 0, USE_LAST_SET|FORCE_REPEAT);`

________________________________________________________________________________
command_size

|            ||
|---         |---|
|Use:        |mandatory|
|Attributes: |`BOOL`|							
|            |`BYTE`|
|            |`WORD`|
|            ||
|Function:   |`BOOL` specifies a command that requires boolean (binary) input, eg.|
|            |a flag that can be turned on or off.|
|            |`BYTE` specifies a command that requires byte-sized (8-bit) input.|
|            |`WORD` specifies a command that requires word-sized (16 bit) input.|
|            ||
|            |MDAL does not differentiate between signed and unsigned values.|
________________________________________________________________________________
command_name

|            ||
|---         |---|
|Use:        |mandatory|
|Syntax:     |An uppercase string.|
|            ||
|Function:   |Specifies the name under which the command will be available to the|
|            |user.|
________________________________________________________________________________
default_value

|            ||
|---         |---|
|Use:        |mandatory|
|Syntax:     |(1) a boolean, decimal or hexadecimal value that matches the command size|
|            |(2) a lowercase string|
|            |(3) SUBSTITUTE_FROM(<i>command</i>)
|            ||
|Function:   |Specifies the default value taken by the user command. This value|
|            |will be used in field composition if the user has not set any value|
|            |for the command, or after the command is reset by INIT_DEFAULTS.|
|            |If the SUBSTITUTE_FROM(<i>command</i>) form is used, the default value|
|            |will be substituted from the specified command (usually a global constant).| 
________________________________________________________________________________
flags

|            ||
|---         |---|
|Use:        |optional|
|Attributes: |<pre>AUTO(<i>value</i>)</pre>|
|            |`FORCE_INT`|
|            |`FORCE_REPEAT`|
|            |`FORCE_STRING`|
|            |<pre>FORCE_SUBSTITUTION(<i>substitution_list</i>)</pre>|
|            |`GLOBAL_CONST`|
|            |<pre>RANGE(<i>lower_limit, upper_limit</i>)</pre>|
|            |`USE_LAST_SET`|
|            |`TBL_POINTER`|
|            |
|Function:   |`ALLOW_MODIFIERS`|
|            |Specify that common arithmetic operators may be used to modify arguments to this command.|
|            |This flag is ignored by the reference compiler, but may be read in other implementations.|
|            ||
|            |<pre>AUTO(<i>value</i>)</pre>|
|            |Specify that users do not need to supply a value for this command. Instead,|
|            |the value given as argument is supplied whenever the command is used.|
|            ||
|            |`FORCE_INT`|
|            |Force the user to supply integer values to the command.|
|            ||
|            |`FORCE_REPEAT`|
|            |Force the command to be set on every row of the pattern, even if the|
|            |user did not set it. The last used value will be substituted. If no|
|            |value has ever been set by the user the default value will be |
|            |substituted.|
|            ||
|            |`FORCE_STRING`|
|            |Force the user to supply strings to the command.|
|            ||
|            |<pre>FORCE_SUBSTITUTION(<i>substitution_list</i>)</pre>|
|            |String input by user is substituted with integer or binary values, as|
|            |specified by the substitution list.|
|            |The substitution list takes the form string=substitution_value.|
|            |Example: FORCE_SUBSTITUTION("foo"=$20, "bar"=$30, "baz"=64)|
|            ||
|            |`GLOBAL_CONST`|
|            |This command specifies a global constant, which can only be set once|
|            |in a module.|
|            ||
|            |<pre>RANGE(<i>lower_limit, upper_limit</i>)</pre>|
|            |Limit numeric input to the range specified by (lower_limit, upper_limit). Does not perform any checks on string input.|
|            ||
|            |`TBL_POINTER`|
|            |Interpret input to this command as pointer to a table.|
|            ||
|            |`USE_LAST_SET`|
|            |Use the last value set by user if the command value is requested by|
|            |field composition and the user has not set a value in the given row.|
|            |Will fall back to the default command value if the command has never|
|            |been set by the user.|
|            ||
|            |`USE_NOTE_NAMES`|
|            |Specify that note names may be used on this command. Note names are not substituted automatically,|
|            |instead they must be provided externally via an asm include, or via a substitution list.|
|            |This flag is ignored by the reference compiler, but may be read by other implementations.|
________________________________________________________________________________



## Field Configuration


Field configurations contains one or more statements defining how the pattern/table data output is composed from the user input commands.

Field statements have the following structure:

field_size([requirements], composition);

Example:   `WORD(REQUIRED(CMDA&CMDB), SET_HI(CMDA), SET_LO(CMDB));`

Additionally, two field-independant requirement status commands can be set. These are `REQUIRE_SEQ_BEGIN()` and `REQUIRE_BLK_BEGIN()`. The former will require all fields to be set at the beginning of the pattern used first in the sequence. The latter will require all fields to be set at the beginning of each pattern.


### Condition Syntax

In some cases, specification of a *condition* is required. Conditions expressions consist of a list of commands, which must be set in the current row in order for the condition to evaluate as true. A command is evaluated as "set" if the user has set it in the current row, or if it is required to be set by another field. The compiler runs two passes to determine the "set" command status.

MDAL's condition evaluation is very primitive. It accepts only logical OR (`|`) or AND (`&`) expressions, and negation with NOT (`!`). OR and AND can not be mixed in a given condition expression. The entire condition phrase can be negated by putting it into brackets and prefixing the `!`. Note: if the !() is used, no additional elements outside the brackets can be specified.


Examples:

|condition   |is met when
|---         |---
|`A&B`         |both A and B are set
|`A|B`         |either A or B, or both are set
|`A&!B`        |A is set and B is not set
|`!(A|B)`      |A is not set and B is not set
|`ALL`         |all available commands are set
|`ANY`         |one or more commands are set
|`NONE`        |no command is set
|            |
|`A&B|C`       |invalid, expression too complex
|`A&!(C&B)`    |invalid, expression too complex


________________________________________________________________________________
field_size

|            ||
|---         |---
|Use:        |mandatory
|Arguments:  |`BYTE`
|	     |`WORD`
|            |
|Function:   |`BYTE` specifies a field that holds a byte (8-bit) value.
|            |`WORD` specifies a field that holds a word (16 bit) value.
|            |
|            |MDAL does not differentiate between signed and unsigned values.

________________________________________________________________________________
requirements

|            ||
|---         |---
|Use:        |optional
|Syntax:     |<pre>REQUIRED(<i>condition</i>)</pre>
|            |
|Function:   |Mark the field as required when *condition* evaluates as true.
|            |
|            |If the condition is left empty (`REQUIRED()`), it will always
|            |evaluate as "true", ie. the field is considered to always be 
|            |required.

________________________________________________________________________________
composition

|            ||
|---         |---
|Use:        |mandatory
|Arguments:  |<pre>SET(<i>command</i>)</pre>
|            |<pre>SET_BITS(<i>bool_command, bitmask, [flags]</i>)</pre>
|            |<pre>SET_IF(<i>condition, bitmask, [flags]</i>)</pre>
|            |<pre>SET_HI(<i>byte_command</i>)</pre>
|            |<pre>SET_LO(<i>byte_command</i>)</pre>
|            |
|Flags:      |`CLEAR` - clear field value
|            |`CLEAR_HI` - clear high byte of field value
|            |`CLEAR_LO` - clear low byte of field value
|            |	   
|Function:   |`SET`
|            |If the specified *command* is set by user or marked as required, 
|            |set the field to to value provided by the command.
|            |Only one occurance of this argument may be used per field.
|            |
|            |`SET_BITS`
|            |If the specified *bool_command* evaluates as true, binary OR the
|            |field with the specified bitmask value. 
|            |
|            |`SET_IF`
|            |If the specified *condition* evaluates as true, binary OR the field
|            |with the specified bitmask value.
|            |
|            |`SET_HI`
|            |If the specified *command* is set by user or marked as required,
|            |set the high byte of the field to the value provided by the command.
|            |This argument can only be used in WORD-sized fields.
|            |Only one occurance of this argument may be used per field.
|            |
|            |`SET_LO`
|            |If the specified *command* is set by user or marked as required,
|            |set the low byte of the field to the value provided by the command.
|            |Only one occurance of this argument may be used per field.

________________________________________________________________________________




## `CFG_SEQUENCE{}` - Sequence Configuration


The sequence configuration block contains statements that concern the generation
of sequence data.

________________________________________________________________________________
`MAX_LENGTH`

|            ||
|---         |---
|Syntax:     |<pre>MAX_LENGTH(<i>limit</i>);</pre>
|Use:        |optional
|            |
|Function:   |Set the maximum allowed length of the sequence to *limit*.
_______________________________________________________________________________
`USE_END`

|            ||
|---         |---
|Syntax:     |<pre>USE_END(<i>asm_statement</i>);</pre>
|Use:        |optional
|            |
|Function:   |Enable termination of the sequence with an end marker, and specify
|            |the assembly directive to be used.
|	     |
|Example:    |`USE_END("dw 0");`
________________________________________________________________________________
`USE_LABEL`

|            ||
|---         |---
|Syntax:     |<pre>USE_LABEL(<i>asm_label</i>);</pre>
|Use:        |optional
|            |
|Function:   |Provide a label to be used before the sequence. If not set, a comment
|            |(";sequence") is prepended to the sequence.
|            |
|Example:    |`USE_LABEL("mysequence");`
________________________________________________________________________________
`USE_LOOP`

|            ||
|---         |---
|Syntax:     |<pre>USE_LOOP(<i>type, label_name</i>);</pre>
|Use:        |optional
|            |
|Function:   |Enable setting of a loop point in the sequence, and specify the type
|            |of loop point, and the name of the label that will be used.
|            |	   
|            |The following types can be used:
|            |`LABEL`      - output label only
|            |`POINTER`    - output a pointer statement at the end of the sequence
|            |               (after the end marker if any is present)
|            |
|Example:    |`USE_LOOP(LABEL, "loopPoint");`
________________________________________________________________________________
`USE_TRACKS`

|            ||
|---         |---
|Syntax:     |<pre>USE_TRACKS(<i>amount</i>);</pre>
|Use:        |mandatory
|            |
|Function:   |Specify the number of tracks in the sequence.
|            |
|            |Currently, only single-track sequences are supported.
|            |
|Example:    |`USE_TRACKS(1);`
________________________________________________________________________________




## `CFG_BLOCK{}` - Data Block Configuration


Data block configurations define the data block types to be used in the configuration.
Data blocks can be patterns, tables, or other generic blocks. At least one data block type must be specified. The first data block type must be of base type "PATTERN" (see `TYPE()` section below).

________________________________________________________________________________
`ID()`

|            ||
|---         |---
|Syntax:     |<pre>ID("<i>unique_name</i>");</pre>
|Use:        |mandatory
|            |
|Function:   |Provide a unique ID for the given block type.
________________________________________________________________________________
`TYPE()`

|            ||
|---         |---
|Syntax:     |<pre>TYPE(<i>flag</i>);</pre>
|Flags:      |`PATTERN`
|            |`TABLE`
|            |`GENERIC`
|Use:        |mandatory
|            |
|Function:   |Specify the block's base type.
________________________________________________________________________________
`INIT_DEFAULTS`

|            ||
|---         |---
|Syntax:     |`INIT_DEFAULTS;`
|Use:        |optional
|            |
|Function:   |Force command values to be reset to their defaults at the beginning
|            |of a block instance. Unless this statement is used, commands will always 
|	     |inherit their current value from their last use.
________________________________________________________________________________
`LABEL_PREFIX()`

|            ||
|---         |---
|Syntax:     |<pre>LABEL_PREFIX(<i>asm_label</i>);</pre>
|Use:        |optional
|            |
|Function:   |Set the prefix to be used for block labels. Defaults to "mdb_*ID*".
|            |
|Example:    |`LABEL_PREFIX("mycoolprefix_");
________________________________________________________________________________
`MAX_LENGTH()`

|            ||
|---         |---
|Syntax:     |<pre>MAX_LENGTH(<i>limit</i>);</pre>
|Use:        |optional
|            |
|Function:   |Set the maximum allowed block length to *limit*.
________________________________________________________________________________
`USE_END()`

|            ||
|---         |---
|Syntax:     |<pre>USE_END(<i>asm_statement</i>);</pre>
|Use:        |optional
|            |
|Function:   |Enable termination of blocks with an end marker, and specify the 
|            |assembly directive to be used.
|            |	   
|Example:    |`USE_END("db 0");`
________________________________________________________________________________
`REQUIRE_SEQ_BEGIN()`

|            ||
|---         |---
|Syntax:     |<pre>REQUIRE_SEQ_BEGIN();</pre>
|Use:        |optional, only available if base type is PATTERN
|            |
|Function:   |Specify that all block fields are required for the first pattern in the sequence.
________________________________________________________________________________
`REQUIRE_BLK_BEGIN()`

|            ||
|---         |---
|Syntax:     |<pre>REQUIRE_BLK_BEGIN();</pre>
|Use:        |optional
|            |
|Function:   |Specify that all block fields are required at the beginning of a block instance.
________________________________________________________________________________

## `CFG_SAMPLES{}` - Sample Data Configuration


The sample data configuration block contains statements defining the use and 
formatting of output sample data.

This feature is not implemented yet.

________________________________________________________________________________
