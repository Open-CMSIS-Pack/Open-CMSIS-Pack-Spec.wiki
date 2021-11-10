# Open-CMSIS-Pack

Welcome to the Open-CMSIS-Pack wiki!

## Contribute schema changes

Contribution to Open-CMSIS-Pack schema files need to be done carefully. The
schema files have a wide impact to tools and content across the ecosystem.

- Architectural changes require an approved [ADR](../tree/main/doc/adr) before
  being implemented.
- Changes to schema files shall be raised as a pull request to this repo. On
  PR creation one can select the template for schema changes. This adds
  some structure including a checklist to the description.
- Modifying a schema definition requires attention to:
  - The schema file itself, e.g. the XSD file in [./schema](../tree/main/schema)
    folder.
  - The documentation, see the [./doxygen](../tree/main/doxygen) folder.
  - The automated checks, see the [workflow](../tree/main/.github/workflows/schema.yaml)
    file.
  - Extensions to [PackChk](https://github.com/Open-CMSIS-Pack/devtools/tree/main/tools/packchk)
    tool by raising an associated PR to [Open-CMSIS-Pack/devtools](https://github.com/Open-CMSIS-Pack/devtools).
