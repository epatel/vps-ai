# API Contracts ⚗️

## Problem

Two programs exchange data, and each side has its own hand-written description of the format. The descriptions
drift apart. A field gets a new unit on one side, or a struct gets different padding. Each side passes its own tests,
because it encodes and decodes with the same mistake. The error shows up later as wrong values, not as a failure.

If the two programs are also released separately, an old copy of one meets a new copy of the other. Without a version
in the data, neither can tell.

This applies to any format that two separately built programs must agree on: HTTP, RPC, a USB or serial protocol, a
message queue, a file format.

## Rules for every contract

1. **One definition, in its own file.** Describe the format in a schema language, not in the code of either side. That
   file is the single source of truth for messages, fields, types, units, byte order, limits, error codes and shared
   constants.
2. **Both sides use that file.** Tools generate the types, encoders, decoders and constants for each language, or
   validate against the file at runtime. Nobody writes or edits a second copy by hand.
3. **Test every language against the same example messages.** Commit the encoded messages together with their decoded
   values. They find byte-order, padding and sign errors that a round trip in one language cannot find.
4. **Convert at the edge.** Generated code only encodes, decodes and checks. Convert to the program's own types there,
   so that the rest of the code does not depend on the format.

## More rules when the two sides are released separately

Examples are firmware and an app, a public API, or files that a user keeps. If both sides always deploy together from
one repo, skip this section. Frozen versions and adapters are then only extra work.

5. **The receiver can read the version before it decodes the rest.** Where the version goes depends on the format:

   | Format | Where the version goes |
   |---|---|
   | HTTP | the path (`/v1/`) or a header |
   | USB, serial, sockets, long-lived RPC sessions | agreed at connect: one side lists what it supports, the other picks the highest version they share |
   | Files and queued messages | a header or envelope field |

   If the two sides share no version, stop with a clear message. Never guess.
6. **A released version never changes its meaning.** A change to an existing field, its layout, unit, scale or sign
   convention needs a new version.
7. **A compatible addition can stay in the same version**, but only where the format lets old readers skip what they do
   not know. Optional JSON fields and new Protocol Buffers field numbers are examples. In a fixed binary layout, every
   change is a new version.
8. **Each version has its own complete definition file** and its own generated code, so that two versions can work side
   by side. One adapter per version translates to the internal types.
9. **Dropping a version is a deliberate, recorded decision.** Then delete its definition, generated code and adapter.

## Choosing the definition language

Use an existing language when it fits. Write a generator only for small, fixed layouts.

| Contract | Definition |
|---|---|
| HTTP with JSON | OpenAPI or TypeSpec. JSON Schema for single documents |
| RPC or messages between services | Protocol Buffers |
| Messages to a microcontroller, flexible fields | Protocol Buffers with nanopb |
| Fixed binary layout, large arrays, no copy | a small YAML or TOML file and a short generator script in the repo |

If the project already has a contract language, keep it.

## Example layout

```
api/<name>/v1.yaml      the definition, frozen in meaning after release
api/<name>/v2.yaml      the next version, a complete file, not a patch on v1
api/<name>/vectors/     example messages per version: encoded form and decoded values
api/generate.py         one command makes the code for all languages and versions
```

- Generated files start with "generated from …, do not edit". Put the version in their name or namespace.
- Commit the generated code if a build would otherwise need extra tools. Then a check must generate it again and fail
  on any difference.

To add a version, write the complete definition and its example messages, generate the code, and add the adapter on
each side. Announce support for the new version only in the commit that can handle it.

## When to apply

Apply this when two programs that are built separately exchange data, and the project controls at least one side. If
another party owns the format, use their published definition and pin its version. Do not write your own.

Do not apply it to function calls inside one program, or to throwaway test commands with a single user.

## Evidence

The pattern comes from one project: a USB protocol between a microcontroller and a host, with generated code in four
languages. Its first version was still a draft when this card was written, so the step from one version to the next is
not proven there. Treat the pattern as experimental.
