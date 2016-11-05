# About

MDAL (The Music Data Abstraction Language) is a veritable, text-based [audio programming language](https://en.wikipedia.org/wiki/Audio_programming_language) specifically tailored for use with sound drivers operating on low-level devices such as [sound chips](https://en.wikipedia.org/wiki/Sound_chip) and simple [DACs](https://en.wikipedia.org/wiki/Digital-to-analog_converter).

While traditional low-level music description languages such as ABC or the Music Macro Language are essentially abstractions of western sheet music notation, MDAL instead has strong roots in [tracker music](https://en.wikipedia.org/wiki/Music_tracker). The MDAL syntax adheres to several key elements of tracker modules:

- Song structure is broken down into patterns, which are linked via a sequence matrix.
- Time flow is represented vertically.
- The concept of measures and note values has no direct representation in MDAL, instead note length is measured in steps and ticks.

MDAL is a language without a pre-defined nomenclature. Aside from a rudimentary set of structural conventions, there a no fixtures - the entire instruction set is customizable. Customization is provided through standardized configuration files, which are parsed and interpreted by an MDAL compiler at runtime. This enables programmers to adapt both user input and data output to the specific needs of their sound drivers/player routines.

# Current Status

Both the language specification and the reference compiler are currently at a very early stage. Nevertheless, basic functionality is in place, and the compiler already generates valid data for a few different example configurations.

# Getting Started

MDAL documentation is split into two parts - user reference and programmer's reference.

If you're a musician wishing to compose music using MDAL, then the [User Reference](https://github.com/utz82/MDAL/wiki/User-Reference) is the one you want to read.

If you have written your own low level sound routine and want to add MDAL support, then the [Programmer's Reference](https://github.com/utz82/MDAL/wiki/Programmer's-Reference) is the place to get started for you.