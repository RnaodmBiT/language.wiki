# language

This project is an attempt to create a functioning toy language that is concise, usable, and extendable. This is being undertaken primarily as an educational project.

## Syntax

`TODO: Create a full page on this.`

The goal of the syntax is to be unambiguous and concise. The design choices will follow C as a base for its familiarity, but modified as needed to avoid conflicts. Automatic type inference is desired as this will reduce the code required. Side effects should be obvious and the compiler should be able to inform the user of why they are having problems.

## Execution

`TODO: Create a full page on this.`

The end goal is to generate complete optimised binaries. Whether these are intended to be standalone or embedded is yet to be determined. This will probably required a modular approach to the code generation design and make use of the LLVM infrastructure to generate the final binary. This should result in a simple code-generation scheme that can be swapped out for other generators.