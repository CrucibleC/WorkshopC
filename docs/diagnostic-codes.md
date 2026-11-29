[← Previous: Preset rationale](preset-rationale.md)

# Diagnostic codes

Every diagnostic that WorkshopC reports ends with a code, e.g. `[CCW0801]`, which identifies exactly which check reported it. This page explains how the codes are built and lists every code with the rule it belongs to.

## Contents

- [Code format](#code-format)
- [Where codes appear](#where-codes-appear)
- [All codes](#all-codes)

## Code format

Codes have the form `CCWrrcc`:

| Part | Meaning |
|------|---------|
| `CCW` | CrucibleC WorkshopC |
| `rr` | The rule. Rules are numbered in the order they were added, which is mostly the order of the default config. `00` is WorkshopC itself: its suppression checks, and files it could not analyze. |
| `cc` | The check within the rule, starting at `01`. |

A code says nothing about severity, since the level of every rule is set in the config. The same code can be a warning in one project and an error in another.

Codes are stable. They are never renumbered or reused: a removed check leaves its code unused, and a new check gets the next free number of its rule. Scripts, CI filters and documentation can rely on them.

## Where codes appear

- **Terminal and text files:** at the end of each diagnostic line, in brackets. See [reading the output](usage.md#reading-the-output).
- **JSON files:** as `code`, together with a readable `name`, e.g. `use-after-move`.
- **SARIF files:** as the `ruleId` of each result. The run's rule list describes every code with its name and a short description.

Suppressions work on sections of code, not on codes: `// WorkshopC off` turns off every rule for the lines it covers. See [Suppressing rules](rules.md#suppressing-rules).

## All codes

The group rows link to the rule that reports the codes below them. `CCW0001`, `CCW0003`, `CCW0004` and `CCW0005` are always checked and reported as errors. Every other code belongs to a rule that is configured in the config.

| Code | Name | Reported when |
|------|------|---------------|
| | **00 — WorkshopC itself: [suppressions](rules.md#suppressing-rules) and [analyzed files](usage.md#which-files-are-analyzed)** | |
| `CCW0001` | `suppression-not-turned-back-on` | 'WorkshopC off' is never turned back on with 'WorkshopC on' in the same file |
| `CCW0002` | `suppression-missing-reason` | 'WorkshopC off' is not followed on the next line by a comment starting with 'Reason: ' |
| `CCW0003` | `suppression-on-without-off` | 'WorkshopC on' without a preceding 'WorkshopC off' in the same file |
| `CCW0004` | `suppression-nested` | 'WorkshopC off' while already turned off, suppressions can not be nested |
| `CCW0005` | `no-compile-command` | A file has no entry in compile_commands.json, so it was not analyzed |
| | **01 — [Enum](rules.md#enum-rule)** | |
| `CCW0101` | `enum-not-allowed` | Enums are not allowed |
| `CCW0102` | `enum-missing-typedef` | An enum must have a typedef |
| `CCW0103` | `enum-init-not-member` | An enum variable must be initialized with a member of its enum or an explicit cast |
| `CCW0104` | `enum-assignment-not-member` | An enum value must be assigned a member of its enum or an explicit cast |
| `CCW0105` | `enum-arithmetic` | An enum value may not be modified with arithmetic (compound assignment, ++ or --) |
| `CCW0106` | `enum-argument-not-member` | An enum argument must be a member of its enum or an explicit cast |
| | **02 — [Private](rules.md#private-rule)** | |
| `CCW0201` | `private-access-outside-function` | A private field is accessed outside of any function |
| `CCW0202` | `private-access` | A private field is accessed from a function that is not a static getter or setter in a .c file |
| | **03 — [Private alternative](rules.md#private-alternative-rule)** | |
| `CCW0301` | `private-alternative-access-outside-function` | A private field is accessed outside of any function |
| `CCW0302` | `private-alternative-access` | A private field is accessed from a function that is not named after its struct and does not take 'self' |
| | **04 — [Function pointer](rules.md#function-pointer-rule)** | |
| `CCW0401` | `function-pointer-missing-typedef` | A function pointer variable, parameter, struct field or return type is declared without a typedef |
| | **05 — [Typedef struct](rules.md#typedef-struct-rule)** | |
| `CCW0501` | `struct-missing-typedef` | A struct must have a typedef |
| | **06 — [Assignment](rules.md#assignment-rule)** | |
| `CCW0601` | `variable-uninitialized` | A variable must be initialized at declaration |
| `CCW0602` | `array-uninitialized` | An array must be initialized at declaration |
| `CCW0603` | `pointer-object-zero-initialized` | An object containing pointers may not be initialized with {0} |
| `CCW0604` | `null-pointer-field-initializer` | NULL is used in the initializer of a pointer field |
| `CCW0605` | `null-pointer-array-initializer` | NULL is used in the initializer of an array of pointers |
| `CCW0606` | `pointer-array-partially-initialized` | An array of pointers must explicitly initialize every element |
| `CCW0607` | `mutable-argument-pointer` | The address of an argument is taken as a pointer to non-const |
| `CCW0608` | `pointer-assigned-null` | A pointer is assigned or initialized with NULL |
| `CCW0609` | `pointer-field-assigned-null` | A pointer field is assigned NULL |
| `CCW0610` | `argument-reassigned` | A function argument is reassigned, or changed with ++ or -- |
| `CCW0611` | `by-value-argument-modified` | A field of a by-value argument is modified |
| `CCW0612` | `null-argument` | NULL is passed as an argument |
| | **07 — [Prefix namespace](rules.md#prefix-namespace-rule)** | |
| `CCW0701` | `missing-namespace-prefix` | A name does not start with the namespace prefix of its file |
| `CCW0702` | `missing-include-guard` | A header does not have the expected include guard |
| | **08 — [Null check](rules.md#null-check-rule)** | |
| `CCW0801` | `dereference-before-null-check` | A pointer parameter is dereferenced before it is checked for null |
| | **09 — [Argument pointer movement](rules.md#argument-pointer-movement-rule)** | |
| `CCW0901` | `movement-tag-missing` | A non-const pointer parameter has no movement attribute |
| `CCW0902` | `movement-tag-mismatch` | The movement attribute of a parameter differs between declaration and definition |
| `CCW0903` | `movement-tag-not-on-parameter` | A movement attribute is used on something other than a parameter of a function or function pointer type |
| `CCW0904` | `borrowed-pointer-moved` | A modify or out parameter is moved to another function |
| `CCW0905` | `operator-on-untagged-parameter` | A callsite operator is used for a parameter without a movement attribute |
| `CCW0906` | `operator-disabled` | A callsite operator is used while that kind of callsite operator is disabled |
| `CCW0907` | `operator-missing` | A callsite operator is missing for a parameter with a movement attribute |
| `CCW0908` | `use-after-move` | A pointer is used after it may have been moved |
| `CCW0909` | `function-pointer-movement-tag-mismatch` | A function or function pointer with other movement tags is assigned or passed to a function pointer, or called with it through a conditional |
| `CCW0910` | `copied-pointer-moved` | A pointer that has been copied to or from another pointer is moved |
| `CCW0911` | `moved-field-not-reassigned` | A moved pointer field is not given a new value right after the move |
| `CCW0912` | `pod-creator-move-parameter` | The creator function of a pod struct has a parameter tagged move, while the struct resource management rule is on |
| | **10 — [Struct resource management: struct definitions](rules.md#struct-resource-management-rule-raii)** | |
| `CCW1001` | `struct-invalid-constructor` | A struct does not have exactly one pod, raii or free constructor function |
| `CCW1002` | `struct-missing-destroy` | A raii struct is missing its destroy function |
| `CCW1003` | `struct-missing-copy` | A raii struct is missing its copy function |
| `CCW1004` | `struct-missing-move` | A raii struct is missing its move function |
| `CCW1005` | `struct-missing-return` | A raii struct is missing its return function |
| `CCW1006` | `struct-missing-valid` | A raii struct is missing its validation function |
| | **11 — [Struct resource management: initialization and assignment](rules.md#struct-resource-management-rule-raii)** | |
| `CCW1101` | `pod-init` | A pod struct variable is not initialized from a function return value, another struct variable or a field |
| `CCW1102` | `raii-init` | A raii struct variable is not initialized from a function return value |
| `CCW1103` | `pod-array-init` | A pod struct array does not initialize every element from a function return value, another struct variable or a field |
| `CCW1104` | `raii-array-multidimensional` | A raii struct array outside of a struct has more than one dimension |
| `CCW1105` | `raii-array-init` | A raii struct array does not initialize every element from a function return value |
| `CCW1106` | `raii-array-missing-destroy-array` | A raii struct array is used but the struct has no array destroy function |
| `CCW1107` | `struct-array-not-allowed` | An array of this kind of struct is only allowed inside structs |
| `CCW1108` | `raii-reassigned` | A raii struct is reassigned with another struct value |
| `CCW1109` | `pod-argument` | A pod struct argument is not a function return value, another struct variable or a field |
| `CCW1110` | `raii-argument` | A raii struct argument is not a function return value |
| `CCW1111` | `pod-field-not-pod` | A struct field inside a pod struct is not a pod struct |
| `CCW1112` | `move-not-value-ref` | A raii move function is given something other than the address of a variable |
| | **12 — [Struct resource management: destruction](rules.md#struct-resource-management-rule-raii)** | |
| `CCW1201` | `raii-not-destroyed` | A raii struct variable or array is not destroyed before scope exit |
| `CCW1202` | `raii-parameter-not-destroyed` | A raii struct parameter is not destroyed before scope exit |
| `CCW1203` | `raii-use-after-destroy` | A raii struct, or a span viewing an array of them, is used after being destroyed |
| `CCW1204` | `destroy-not-value-ref` | A raii destroy function is given something other than the address of a variable |
| `CCW1205` | `destroy-array-first-argument` | The first argument of an array destroy function is not the array itself |
| `CCW1206` | `destroy-array-size` | The second argument of an array destroy function is not the size of the array |
| `CCW1207` | `raii-destroy-not-reverse-order` | A raii struct is destroyed before a later-declared raii struct |
| `CCW1208` | `raii-field-not-destroyed` | A raii field is never destroyed in the destroy function of its struct |
| `CCW1209` | `raii-field-destroy-misplaced` | A raii field is not destroyed directly in the destroy function body or directly inside an if statement there, together with the other raii fields |
| `CCW1210` | `raii-field-multiple-destroy-calls` | A raii field has multiple destroy calls in the destroy function of its struct |
| `CCW1211` | `raii-field-destroys-interrupted` | A return, goto or label between the raii field destroys may leave a struct partly destroyed |
| | **13 — [Struct resource management: return values](rules.md#struct-resource-management-rule-raii)** | |
| `CCW1301` | `raii-return-function-outside-return` | A raii return function is used outside of a return statement |
| `CCW1302` | `pod-return` | A function returning a pod struct does not return a function return value, another struct variable or a field |
| `CCW1303` | `raii-return` | A function returning a raii struct does not return a function call |
| `CCW1304` | `raii-return-member-access` | A member is accessed directly on a raii struct returned by a function |
| `CCW1305` | `raii-return-discarded` | A raii struct returned by a function is discarded |
| | **14 — [Interfaces: vtables](rules.md#vtables)** | |
| `CCW1401` | `vtable-field-not-function-pointer` | A field of a vtable struct is not a function pointer |
| `CCW1402` | `vtable-function-missing-object-parameter` | A function pointer in a vtable struct does not take a `void*` or `const void*` as its first parameter |
| `CCW1403` | `vtable-not-static-const` | A vtable variable is not declared `static const` |
| `CCW1404` | `vtable-not-initialized` | A vtable variable is not initialized at declaration with braces |
| `CCW1405` | `vtable-missing-function` | A vtable initializer does not give an element for every function pointer of the vtable struct |
| `CCW1406` | `vtable-element-not-function` | A vtable initializer element is not a function, e.g. `NULL` or `0` |
| | **15 — [Interfaces: interfaces](rules.md#interfaces)** | |
| `CCW1501` | `interface-field-count` | An interface struct does not have exactly two fields, an object and a vtable |
| `CCW1502` | `interface-object-field` | The first field of an interface struct is not a `void*` named `object`, or a `const void*` for a const interface |
| `CCW1503` | `interface-vtable-field` | The second field of an interface struct is not a pointer to a const vtable struct named `vtable` |
| `CCW1504` | `interface-field-not-private` | A field of an interface struct is not marked private for the private alternative rule |
| | **16 — [Restricted malloc](rules.md#restricted-malloc-rule)** | |
| `CCW1601` | `restricted-malloc` | A memory function is used outside of the allowed functions |
| | **17 — [Single return](rules.md#single-return-rule)** | |
| `CCW1701` | `multiple-returns` | A function has more than a single return |
| `CCW1702` | `missing-final-return` | A function does not end with a return statement |
| | **18 — [Strict switch](rules.md#strict-switch-rule)** | |
| `CCW1801` | `switch-fallthrough` | A switch case does not end with a break or return |
| `CCW1802` | `switch-missing-default` | A switch statement has no default case |
| | **19 — [Global variable](rules.md#global-variable-rule)** | |
| `CCW1901` | `global-missing-prefix` | A global variable does not start with the required prefix |
| `CCW1902` | `global-not-capitals` | A global variable is not written in capital letters |
| `CCW1903` | `global-not-static` | A global variable is not static |
| `CCW1904` | `global-not-const` | A global variable is not const all the way through |
| `CCW1905` | `global-static-in-header` | A static variable is defined in a header |
| | **20 — [Reference pointer](rules.md#reference-pointer-rule)** | |
| `CCW2001` | `reference-invalid-argument` | The argument for a reference parameter is not the address of an object or another reference |
| `CCW2002` | `reference-reassigned` | A reference pointer is reassigned |
| `CCW2003` | `reference-tag-on-non-pointer` | A reference tag is used on a parameter that is not a pointer |
| `CCW2004` | `reference-tag-not-on-parameter` | A reference tag is used on something other than a parameter of a function or function pointer type |
| `CCW2005` | `function-pointer-reference-tag-mismatch` | A function or function pointer with other reference tags is assigned or passed to a function pointer, or called with it through a conditional |
| `CCW2006` | `reference-declaration-tag-mismatch` | A reference tag differs between declarations of the same function |
| `CCW2007` | `reference-move-parameter` | A parameter is both a reference and tagged move, while the argument pointer movement rule is on |
| `CCW2008` | `reference-moved` | A reference is given to a move parameter, while the argument pointer movement rule is on |
| `CCW2009` | `reference-invalid-initializer` | A reference variable or field is initialized with a value that may be null |
| `CCW2010` | `reference-not-initialized` | A reference variable or field is not given a value when it is declared |
| `CCW2011` | `reference-invalid-return` | A function that returns a reference returns a value that may be null |
| `CCW2012` | `reference-to-local-returned` | A function that returns a reference returns the address of a local variable |
| | **21 — [Function discard](rules.md#function-discard-rule)** | |
| `CCW2101` | `function-return-discarded` | A non-void function return value is discarded |
| | **22 — [Array struct](rules.md#array-struct-rule)** | |
| `CCW2201` | `array-outside-struct` | An array is declared outside a struct field |
| `CCW2202` | `array-passed-to-non-library-function` | A struct array field is passed to a non-standard-library and non-third-party function |
| `CCW2203` | `array-struct-name-ending` | A struct holding only an array does not end with the array struct suffix and/or the element counts of the array |
| `CCW2204` | `array-struct-name-prefix` | A struct holding only an array of project structs does not start with the name of the element struct |
| | **23 — [Span struct](rules.md#span-struct-rule)** | |
| `CCW2301` | `span-invalid-definition` | A span struct does not contain only `data` and `size` fields |
| `CCW2302` | `span-uninitialized` | A span struct is not initialized at declaration |
| `CCW2303` | `span-array-count` | A span array initializer or pod creator does not use the array element count |
| `CCW2304` | `span-array-passed-to-non-library-function` | An array is passed to a function that is not a standard-library, third-party, span, or pod function |
| `CCW2305` | `span-const-mismatch` | A span struct holds a pointer to const data, or a const span struct a pointer to non-const data |
| `CCW2306` | `span-data-passed-to-non-library-function` | The data of a span, or a pointer returned by a function named after it, is passed to a function that is not a standard-library or third-party function |
| `CCW2307` | `span-missing-after-array` | An array outside of a struct is not followed right away by a span variable holding the whole array |
| `CCW2308` | `span-data-outside-wrapper` | The data of a span is passed on outside of a static function with a single statement |
| `CCW2309` | `array-used-after-span` | An array that has a span is used directly instead of through its span |
| | **24 — [Const field](rules.md#const-field-rule)** | |
| `CCW2401` | `const-field` | A struct field is const itself, e.g. `const int` or `int* const`, a pointer to const is allowed |
| | **25 — [No goto](rules.md#no-goto-rule)** | |
| `CCW2501` | `goto-not-allowed` | A goto statement is used, including a computed goto |
| | **26 — [Typedef number](rules.md#typedef-number-rule)** | |
| `CCW2601` | `number-type-without-typedef` | A declaration uses a built-in number type such as `int` directly instead of through a typedef, e.g. `int32_t` |
| `CCW2602` | `number-literal-in-plain-char` | A number literal becomes the value of a plain `char`, instead of a character literal |
| `CCW2603` | `number-typedef-without-static-assert` | A typedef of a built-in number type is not followed directly by a static assert on its size |
| | **27 — [Lightweight struct resource management](rules.md#lightweight-struct-resource-management-rule)** | |
| `CCW2701` | `lightweight-struct-invalid-creator` | A struct does not have exactly one lightweight data default function or owning alloc function |
| `CCW2702` | `lightweight-struct-missing-free` | A lightweight owning struct is missing its free function |
| `CCW2703` | `lightweight-struct-missing-copy` | A lightweight owning struct is missing its copy function |
| `CCW2704` | `lightweight-owning-return-discarded` | A lightweight owning struct returned by a function is discarded or has a member read directly on it |
| `CCW2705` | `lightweight-data-uninitialized` | A lightweight data struct variable or array is not initialized at its declaration |
| `CCW2706` | `lightweight-data-incomplete-initializer` | An initializer list of a lightweight data struct does not give every field, or every array element, a value |
| `CCW2707` | `lightweight-data-zero-init` | A lightweight data struct is zero-initialized with `{0}` or `{}` while `allow_lightweight_pod_zero_init` is `false` |
| `CCW2708` | `lightweight-data-owning-field` | A lightweight data struct has a lightweight owning struct field |
| `CCW2709` | `lightweight-owning-invalid-initializer` | A lightweight owning struct variable is initialized with something other than `{0}`, `{}`, an owned variable or a function return value |
| `CCW2710` | `lightweight-owning-not-zero-initialized` | A lightweight owning struct variable is not zero-initialized while `demand_lightweight_owning_struct_zero_init` is `true` |
| `CCW2711` | `lightweight-owning-not-created` | A lightweight owning struct variable is not created with its alloc or copy function in the statement right after its declaration |
| `CCW2712` | `lightweight-owning-recreated` | The alloc or copy function is called on a lightweight owning struct variable that may still be alive |
| `CCW2713` | `lightweight-owning-reassigned` | A lightweight owning struct is assigned a whole struct value, other than a move into a variable that is no longer alive |
| `CCW2714` | `lightweight-owning-invalid-move-source` | A lightweight owning struct is copied by value from something other than a variable owned by the function |
| `CCW2715` | `lightweight-owning-array` | An array of lightweight owning structs is declared |
| `CCW2716` | `lightweight-owning-global-or-static` | A lightweight owning struct variable is a static local, or a global while `allow_global_lightweight_owning_struct_variables` is `false` |
| `CCW2717` | `lightweight-owning-not-freed` | A lightweight owning struct variable is neither freed nor moved before scope exit |
| `CCW2718` | `lightweight-owning-parameter-not-freed` | A lightweight owning struct parameter is neither freed nor moved before scope exit |
| `CCW2719` | `lightweight-owning-use-after-free` | A lightweight owning struct is used after being freed |
| `CCW2720` | `lightweight-owning-use-after-move` | A lightweight owning struct is used after being moved |
| `CCW2721` | `lightweight-owning-maybe-dead` | A lightweight owning struct freed or moved on only some paths is used, freed, moved or left at scope exit |
| `CCW2722` | `lightweight-owning-dead-in-loop` | A lightweight owning struct declared outside a loop is freed or moved inside it on a path that continues the loop |
| `CCW2723` | `lightweight-owning-free-not-reverse-order` | A lightweight owning struct is freed before a later-declared one |
| `CCW2724` | `lightweight-owning-field-not-freed` | An owning field is never freed in the free function of its struct |
| `CCW2725` | `lightweight-owning-field-free-misplaced` | An owning field is not freed directly in the free function body or directly inside an if statement there, together with the other owning fields |
| `CCW2726` | `lightweight-owning-field-multiple-frees` | An owning field has multiple free calls in the free function of its struct |
| `CCW2727` | `lightweight-owning-field-frees-interrupted` | A return, goto or label between the owning field frees may leave a struct partly freed |
| `CCW2728` | `lightweight-global-missing-alloc-function` | A global lightweight owning struct is not followed directly by its alloc function, whose only statement returns its creation |
| `CCW2729` | `lightweight-global-missing-free-function` | A global lightweight owning struct is not followed, after its alloc function, by its free function, whose only statement frees it |
| `CCW2730` | `lightweight-global-lifecycle-outside-functions` | A global lightweight owning struct is created or freed outside of its own alloc and free functions |
| `CCW2731` | `lightweight-data-positional-initializer` | An initializer list of a lightweight data struct gives a value without naming its field with a designator |
| `CCW2732` | `lightweight-owning-field-not-created` | An owning field is never created in the alloc or copy function of its struct |
| `CCW2733` | `lightweight-owning-field-creation-conditional` | An owning field is created only on some paths of the alloc or copy function of its struct, e.g. inside a branch or after a short-circuit operator |
| `CCW2734` | `lightweight-owning-field-multiple-creations` | An owning field is created more than once in the alloc or copy function of its struct |
| `CCW2735` | `lightweight-owning-field-creations-interrupted` | A return, goto or label before the last owning field creation may leave fields that the free function frees uncreated |
| `CCW2736` | `lightweight-owning-goto-unsupported` | A goto that the ownership analysis can not follow (backward, over the declaration of an owning struct, or computed) is used while lightweight owning structs are in scope |

---

[Back to README](../README.md)
