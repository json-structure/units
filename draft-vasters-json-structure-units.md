---

title: "JSON Structure: Symbols, Scientific Units, and Currencies"
abbrev: "JSON Structure Units"
category: std

docname: draft-vasters-json-structure-units-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date: 2026-12-09
consensus: true
v: 3
area: Web and Internet Transport
workgroup: Building Blocks for HTTP APIs
keyword: Internet-Draft
venue:
  group: TBD
  type: Working Group
  mail: TBD
  arch: TBD
  github: "json-structure/units"
  latest: "https://json-structure.github.io/units/draft-vasters-json-structure-units.html"

author:
 -
    fullname: Clemens Vasters
    organization: Microsoft Corporation
    email: clemensv@microsoft.com

normative:
  RFC2119:
  RFC5646:
  RFC8174:
  IEEE_260.1_2024:
    author:
    - org: Institute of Electrical and Electronics Engineers
    date: May 2024
    seriesinfo:
      DOI: 10.1109/IEEESTD.2024.10530229
      IEEE: 260-1-2024
    target: https://ieeexplore.ieee.org/document/10530229
    title: IEEE Standard for Letter Symbols for Measurement Units (SI and Other Common Units)
  NIST_HB_44_2023:
    author:
    - ins: Butcher
      name: Tina G Butcher
      org: Physical Measurement Laboratory
    - org: National Institute of Standards and Technology
    date: '2023'
    seriesinfo:
      DOI: 10.6028/NIST.HB.44-2023
      NIST Handbooks: 44-2023
    target: https://nvlpubs.nist.gov/nistpubs/hb/2023/NIST.HB.44-2023.pdf
    title: Specifications, Tolerances, and Other Technical Requirements for Weighing and Measuring Devices
  IEC_80000-13_2025:
    author:
    - org: International Electrotechnical Commission
    date: '2025'
    seriesinfo:
      IEC Standards: IEC 80000-13:2025
    target: https://webstore.iec.ch/publication/IEC80000-13-2025
    title: "Quantities and units \u2013 Part 13: Information science"
  IEC_80000-1_2025:
    author:
    - org: International Electrotechnical Commission
    date: '2025'
    seriesinfo:
      IEC Standards: IEC 80000-1:2025
    target: https://webstore.iec.ch/publication/IEC80000-1-2025
    title: "Quantities and units \u2013 Part 1: General"
  IEC_80000-3_2025:
    author:
    - org: International Electrotechnical Commission
    date: '2025'
    seriesinfo:
      IEC Standards: IEC 80000-3:2025
    target: https://webstore.iec.ch/publication/IEC80000-3-2025
    title: "Quantities and units \u2013 Part 3: Space and time"
  IEC_80000-4_2025:
    author:
    - org: International Electrotechnical Commission
    date: '2025'
    seriesinfo:
      IEC Standards: IEC 80000-4:2025
    target: https://webstore.iec.ch/publication/IEC80000-4-2025
    title: "Quantities and units \u2013 Part 4: Electricity and magnetism"
  ISO_4217_2015:
    author:
    - org: International Organization for Standardization
    date: '2015'
    seriesinfo:
      ISO Standards: ISO 4217:2015
    target: https://www.iso.org/standard/42245.html
    title: Codes for the representation of currencies and funds
  JSTRUCT-CORE:
    title: "JSON Structure Core"
    author:
    - fullname: Clemens Vasters
    target: https://json-structure.github.io/core/draft-vasters-json-structure-core.html
  UCUM:
    title: "The Unified Code for Units of Measure"
    author:
      - fullname: Gunther Schadow
      - fullname: Clement J. McDonald
    target: https://ucum.org/ucum
    date: 2017-11-21

informative:


--- abstract

This document specifies "JSON Structure Symbols, Scientific Units, and
Currencies", an extension to JSON Structure Core. This specification defines a
set of annotation keywords for associating scientific unit and currency metadata
and constraints, primarily for use with numeric values.

This extension provides a mechanism for schema authors to
explicitly declare the unit associated with numeric data, thereby enabling
precise mapping between schema representations and external data systems.

--- middle

# Introduction {#introduction}

This document is a companion specification to JSON Structure Core
{{JSTRUCT-CORE}}. It defines annotation keywords that allow numeric types to be
enriched with measurement unit or currency information.

The primary purpose of this extension is to help numeric values be interpreted
consistently by specifying their associated scientific units or currencies.

This specification defines the syntax and semantics of the keywords that
annotate numeric types with scientific unit or currency information.
Implementations of JSON Structure Core that support this extension MUST process
these keywords according to the rules defined herein.

# Conventions {#conventions}

{::boilerplate bcp14}

# Symbol Annotations {#symbol-annotations}

This section defines the keywords used to annotate schema elements with symbols
that accompany values when presented to users.

## The `symbol` Keyword {#symbol-keyword}

The `symbol` keyword provides a mechanism for annotating a schema element with a
symbol that annotates the value of the element when presented to users.

The keyword MAY appear alongside the `type` keyword in object properties or
array items or map values.

- The value of `symbol` MUST be a JSON string.
- The string value of `symbol` SHOULD contain a Unicode character or a
  multi-character symbol that represents the value of the annotated element.
- The `symbol` keyword MAY be used as an annotation on any schema element.
- `symbol` MAY be used in conjunction with `unit` or `currency` annotations or
  independently.

Example:

~~~json
{
  "type": "number",
  "currency": "EUR",
  "symbol": "€"
}
~~~

or

~~~json
{
  "type": "number",
  "unit": "m/s^2",
  "symbol": "m/s²"
}
~~~

or

~~~json
{
  "type": "number",
  "description": "Number of bunnies",
  "symbol": "bunnies"
}
~~~

### The `symbols` Keyword {#symbols-keyword}

The `symbols` keyword provides a mechanism for annotating a schema element with
a set of symbols that annotate the value of the element when presented to users.

The keyword MAY appear alongside the `type` keyword in object properties or
array items or map values.

- The value of `symbols` MUST be a `map`.
- The keys of the `symbols` map MUST be strings that represent a purpose
  indicator. The `lang:` prefix is reserved for language-specific symbols. The
  suffix after the colon specifies the language tag. The language tag MUST
  conform to BCP 47 {{RFC5646}}.
- The values of the `symbols` map MUST be strings that represent the symbol.
- The `symbols` keyword MAY be used as an annotation on any schema element.

Example:

~~~json
{
  "type": "number",
  "description": "Number of bunnies",
  "symbols": {
    "lang:en": "Bunnies",
    "lang:de": "Kaninchen",
    "lang:fr": "Lapins"
  }
}
~~~

# Scientific Unit Annotations {#scientific-unit-annotations}

This section defines the keywords used to annotate numeric types with scientific
unit information.

For `unit`, `ucumUnit`, and `currency`, a numeric underlying type MAY be a
union containing exactly one numeric primitive type and `null`, after resolving
type references. The annotation applies to the numeric branch and has no effect
on `null`. It MUST NOT be applied to a union with another non-null branch.
`symbol` and `symbols` remain general display annotations.

~~~json
{
  "type": ["double", "null"],
  "ucumUnit": "Cel",
  "symbol": "\u00b0C"
}
~~~

## The `unit` Keyword {#unit-keyword}

The `unit` keyword provides a mechanism for annotating a numeric schema (or a
schema based on a numeric extended type such as `number`, `int32`, `uint32`,
`int64`, `uint64`, `int128`, `uint128`, `float`, `double`, or `decimal`) with
its measurement unit.

The keyword MAY appear alongside the `type` keyword in object properties or
array items or map values.

- The value of `unit` MUST be a JSON string.
- The string value of `unit` SHOULD contain:
  - An SI unit symbol or derived unit symbol conforming to the Bureau
    International des Poids et Mesures (BIPM) International System of Units (SI)
    {{IEEE_260.1_2024}}
  - A unit symbol defined in ISO/IEC 80000 series {{IEC_80000-1_2025}}
  - A non-SI unit symbol defined in NIST Handbook 44 Appendix C
    {{NIST_HB_44_2023}}

For "derived" SI units that reflect a multiplication, the unit symbols MUST be
separated by the asterisk character (`*`). For derived units that reflect a
division, the unit symbols MUST be separated by the forward slash (`/`). The
notation for exponentiation MUST be indicated using the caret (`^`). For
example, acceleration SHALL be denoted as `"m/s^2"`.

Units that use Greek-language symbols (including supplementary or derived units)
such as Ohm (`"Ω"`) MUST be denoted with those Greek symbols (using the
corresponding Unicode code points).

The `unit` keyword MAY be used as an annotation on any schema element whose
underlying type is numeric. Schema processors that support JSON Structure
Scientific Units MUST use the value of the `unit` keyword to interpret, convert,
or display numeric values appropriately.

Example:

~~~json
{
  "type": "number",
  "unit": "m/s^2"
}
~~~

## The `ucumUnit` Keyword {#ucum-unit-keyword}

The `ucumUnit` keyword provides a mechanism for annotating a numeric schema
(or a schema based on a numeric extended type such as `number`, `int32`,
`uint32`, `int64`, `uint64`, `int128`, `uint128`, `float`, `double`, or
`decimal`) with its measurement unit using UCUM (Unified Code for Units of
Measure) {{UCUM}} notation.

The keyword MAY appear alongside the `type` keyword in object properties or
array items or map values.

- The value of `ucumUnit` MUST be a JSON string.
- The string value of `ucumUnit` MUST be a valid UCUM unit expression as
  defined in the UCUM specification {{UCUM}}.
- UCUM codes MUST use the case-sensitive ("c/s") variant defined in the UCUM
  specification.
- The `ucumUnit` keyword MAY be used in conjunction with the `unit` keyword.
  When both are present, systems that support UCUM SHOULD prefer the
  `ucumUnit` value for computation and conversion purposes.
- The `ucumUnit` keyword MAY be used as an annotation on any schema element
  whose underlying type is numeric.

Example:

~~~json
{
  "type": "number",
  "unit": "m/s^2",
  "ucumUnit": "m/s2",
  "symbols": {
    "default": "m/s²"
  }
}
~~~

or

~~~json
{
  "type": "number",
  "ucumUnit": "Cel",
  "symbols": {
    "default": "°C"
  }
}
~~~

### Compatibility with the unit Keyword {#ucum-unit-compatibility}

Schemas MAY include both `unit` and `ucumUnit` to support consumers that
understand either notation.

When both are present, the values SHOULD denote the same physical quantity and
unit.

Schema validators MUST NOT reject a schema solely because both keywords are
present.

## Unit Annotations {#unit-annotations}

This is a list of common scientific units that MAY be used with the `unit`.
Units are defined according to ISO/IEC 80000, BIPM SI, and NIST HB44:

| Measure               | `unit`  | Description                             | Reference    |
| --------------------- | ------- | --------------------------------------- | ------------ |
| Length                | `m`     | Meters, SI unit of length               | {{IEC_80000-3_2025}} |
| Velocity              | `m/s`   | Meters per second                       | {{IEC_80000-3_2025}} |
| Acceleration          | `m/s^2` | Meters per second squared               | {{IEC_80000-3_2025}} |
| Weight                | `kg`    | Kilograms, SI unit of mass              | {{IEC_80000-4_2025}} |
| Time                  | `s`     | Seconds, SI unit of time                | {{IEEE_260.1_2024}} |
| Temperature           | `K`     | Kelvin, SI unit of temperature          | {{IEEE_260.1_2024}} |
| Volume                | `L`     | Liters, non-SI unit accepted in SI      | {{IEEE_260.1_2024}} |
| Pressure              | `psi`   | Pounds per square inch, non-SI unit     | {{NIST_HB_44_2023}} |
| Energy                | `J`     | Joules, SI unit of energy               | {{IEEE_260.1_2024}} |
| Power                 | `W`     | Watts, SI unit of power                 | {{IEEE_260.1_2024}} |
| Electrical Resistance | `Ω`     | Ohms, SI unit of electrical resistance  | {{IEEE_260.1_2024}} |
| Electrical Current    | `A`     | Amperes, SI unit of electric current    | {{IEEE_260.1_2024}} |
| Light Intensity       | `cd`    | Candelas, SI unit of luminous intensity | {{IEEE_260.1_2024}} |
| Area                  | `m^2`   | Square meters, SI unit of area          | {{IEEE_260.1_2024}} |
| Volume                | `m^3`   | Cubic meters, SI unit of volume         | {{IEEE_260.1_2024}} |
| Length                | `ft`    | Feet, non-SI unit                       | {{NIST_HB_44_2023}} |
| Volume                | `gal`   | Gallon, non-SI unit                     | {{NIST_HB_44_2023}} |
| Pressure              | `bar`   | Bar, non-SI unit                        | {{NIST_HB_44_2023}} |
| Digital Storage       | `B`     | Bytes, non-SI unit                      | {{IEC_80000-13_2025}} |
| Data Rate             | `bit/s` | Bits per second                         | {{IEC_80000-13_2025}} |

## Unit Prefixes {#unit-prefixes}

The following SI prefixes MAY be used with base units:

| Prefix | Symbol | Factor |
| ------ | ------ | ------ |
| yotta  | Y      | 10²⁴   |
| zetta  | Z      | 10²¹   |
| exa    | E      | 10¹⁸   |
| peta   | P      | 10¹⁵   |
| tera   | T      | 10¹²   |
| giga   | G      | 10⁹    |
| mega   | M      | 10⁶    |
| kilo   | k      | 10³    |
| milli  | m      | 10⁻³   |
| micro  | μ      | 10⁻⁶   |
| nano   | n      | 10⁻⁹   |
| pico   | p      | 10⁻¹²  |
| hecto  | h      | 10²    |

Examples:

- `"km"`: Kilometers
- `"mm"`: Millimeters
- `"μm"`: Micrometers
- `"nm"`: Nanometers
- `"ps"`: Picoseconds
- `"mΩ"`: Milliohms
- `"kΩ"`: Kilohms
- `"MW"`: Megawatts

# Currency Annotations {#currency-annotations}

This section defines the keywords used to annotate numeric types with currency
information.

## The `currency` Keyword {#currency-keyword}

The `currency` keyword provides a mechanism for annotating a numeric schema (or
a schema based on a numeric extended type such as `number`, `int32`, `uint32`,
`int64`, `uint64`, `int128`, `uint128`, `float`, `double`, or `decimal`) with a
currency annotation.

The keyword MAY appear alongside the `type` keyword in object properties or
array items or map values.

- The value of `currency` MUST be a JSON string.
- The string value of `currency` SHOULD contain a three-letter currency code
  conforming to the {{ISO_4217_2015}} standard.
- The `currency` keyword MAY be used as an annotation on any schema element.

Example:

~~~json
{
  "type": "number",
  "currency": "EUR"
}
~~~

## Enabling the Annotations {#enabling-the-annotations}

These annotations can be enabled in a schema or meta-schema by adding the
`JSONStructureUnits` key to the `$uses` clause when referencing the extended
meta-schema:

~~~ json
{
  "$schema": "https://json-structure.org/meta/extended/v0/#",
  "$id": "https://example.com/measurement",
  "name": "Measurement",
  "$uses": [
    "JSONStructureUnits"
  ],
  "type": "object",
  "properties": {
    "name": {
      "type": "decimal",
      "unit": "m/s^2"
    }
  }
}
~~~

The annotations are enabled by default in the validation meta-schema:

~~~ json

{
  "$schema": "https://json-structure.org/meta/validation/v0/#",
  "$id": "https://example.com/measurement",
  "name": "Measurement",
  "type": "object",
  "properties": {
    "name": {
      "type": "decimal",
      "unit": "m/s^2"
    }
  }
}
~~~

# Security and Interoperability Considerations {#security-and-interoperability-considerations}

Alternate unit annotations do not affect the fundamental validation of instance
data. They are purely metadata and MUST be ignored by validators that do not
support this extension. Applications that rely on unit annotations for
conversion or display MUST implement appropriate validation against recognized
standards (BIPM SI and NIST HB44) to ensure consistency.

# IANA Considerations {#iana-considerations}

This document has no IANA actions.

--- back

# Changes from draft-vasters-json-structure-units-03
{:numbered="false"}

- Allowed `unit`, `ucumUnit`, and `currency` on a union of one numeric
  primitive type and `null`; the annotation applies only to the numeric branch.
- Corrected the `$uses` feature name to `JSONStructureUnits` and completed the
  enabling examples.

# Changes from draft-vasters-json-structure-units-01
{:numbered="false"}

- Updated obsolete RFC 4646 reference to RFC 5646 (BCP 47).
- Used correct term "language tag" instead of "language code" in symbols
  section.
- Broadened abstract opening to reflect full scope (symbols, currencies).
- Added `ucumUnit` keyword for UCUM (Unified Code for Units of Measure)
  notation support, enabling interoperability with healthcare and scientific
  systems.

# Changes from draft-vasters-json-structure-units-00
{:numbered="false"}

- Fixed typo in document abbreviation.

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
