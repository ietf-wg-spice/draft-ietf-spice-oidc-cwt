---
title: "OpenID Connect Standard Claims Registration for CBOR Web Tokens"
abbrev: "OpenID Connect Standard Claims for CWT"
category: std

docname: draft-ietf-spice-oidc-cwt-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Secure Patterns for Internet CrEdentials"
keyword:
 - Openid Connect
 - Standard Claims
 - CBOR Web Token
 - CWT
venue:
  group: "Secure Patterns for Internet CrEdentials"
  type: "Working Group"
  mail: "spice@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/spice/"
  github: "ietf-wg-spice/draft-ietf-spice-oidc-cwt"
  latest: "https://ietf-wg-spice.github.io/draft-ietf-spice-oidc-cwt/#go.draft-ietf-spice-oidc-cwt.html"

author:
 - fullname: "Beltram Maldant"
   organization: SimpleLogin
   email: "beltram.ietf@pm.me"

 -
    fullname: Michael B. Jones
    ins: M.B. Jones
    organization: Self-Issued Consulting
    email: michael_b_jones@hotmail.com
    uri: https://self-issued.info/
    country: United States

normative:
  OpenID.Core:
    target: https://openid.net/specs/openid-connect-core-1_0.html
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    date: 2023-12-15
    author:
      - name: Nat Sakimura
      - name: John Bradley
      - name: Michael B. Jones
      - name: Breno de Medeiros
      - name: Chuck Mortimore
  IANA.TimeZones:
      target: https://www.iana.org/time-zones
      title: "Time Zones"
      author:
      - org: IANA
      date: false
  ISO8601‑1:
    target: https://www.iso.org/standard/81801.html
    title: "ISO8601‑1: Date and time — Representations for information interchange — Part 1: Basic rules"
    author:
      - org: ISO
    date: 2022-10
  IANA.CWT.Claims: IANA.cwt

informative:
  RFC8610:

--- abstract

This document registers OpenID Connect standard claims already used in JSON Web Tokens for use in CBOR Web Tokens.


--- middle

# Introduction

OpenID Connect {{OpenID.Core}} is an authentication standard including standard claims already in use for JSON Web Tokens (JWT) {{?RFC7519}}. CBOR Web Tokens (CWT) {{!RFC8392}} have a claims registry, but do not include most of these claims. This draft aims at unifying use of OpenID Connect claims in JWTs and CWTs.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# OpenID Connect Claims {#claims}

This section enumerates the claims defined and registered by OpenID Connect.
It includes the fields necessary for registration of the equivalent CWT claims
in the "CBOR Web Token (CWT) Claims" {{IANA.CWT.Claims}} registry.
The claim names and descriptions are substantially the same as those in {{OpenID.Core}}.

Note that while the "sub" claim is included in the table of claims in
Section 5.1 of {{OpenID.Core}},
it is not included here because it is already registered
in the "CBOR Web Token (CWT) Claims" {{IANA.CWT.Claims}} registry.

## name

{:compact}
Claim Name:
: name

Claim Description:
: End-User's full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User's locale and preferences.

JWT Claim Name:
: name

Claim Key:
: TBD1 (170 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## given_name

{:compact}
Claim Name:
: given_name

Claim Description:
: Given name(s) or first name(s) of the End-User.

JWT Claim Name:
: given_name

Claim Key:
: TBD2 (171 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## family_name

{:compact}
Claim Name:
: family_name

Claim Description:
: Surname(s) or last name(s) of the End-User.

JWT Claim Name:
: family_name

Claim Key:
: TBD3 (172 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## middle_name

{:compact}
Claim Name:
: middle_name

Claim Description:
: Middle name(s) of the End-User.

JWT Claim Name:
: middle_name

Claim Key:
: TBD4 (173 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## nickname

{:compact}
Claim Name:
: nickname

Claim Description:
: Casual name of the End-User that may or may not be the same as the given_name.

JWT Claim Name:
: nickname

Claim Key:
: TBD5 (174 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## preferred_username

{:compact}
Claim Name:
: preferred_username

Claim Description:
: Shorthand name by which the End-User wishes to be referred to.

JWT Claim Name:
: preferred_username

Claim Key:
: TBD6 (175 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## profile

{:compact}
Claim Name:
: profile

Claim Description:
: URL of the End-User's profile page.

JWT Claim Name:
: profile

Claim Key:
: TBD7 (176 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## picture

{:compact}
Claim Name:
: picture

Claim Description:
: URL of the End-User's profile picture. This URL MUST refer to an image file, rather than to a Web page containing an image.

JWT Claim Name:
: picture

Claim Key:
: TBD8 (177 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## website

{:compact}
Claim Name:
: website

Claim Description:
: URL of the End-User's Web page or blog.

JWT Claim Name:
: website

Claim Key:
: TBD9 (178 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## email

{:compact}
Claim Name:
: email

Claim Description:
: End-User's preferred e-mail address.

JWT Claim Name:
: email

Claim Key:
: TBD10 (179 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## email_verified

{:compact}
Claim Name:
: email_verified

Claim Description:
: True if the End-User's e-mail address has been verified; otherwise false. When this Claim Value is true, this means
that the issuer of the CWT took affirmative steps to ensure that this e-mail address was controlled by the End-User at the time the
verification was performed. The means by which an e-mail address is verified is context specific, and dependent upon
the trust framework or contractual agreements within which the parties are operating.

JWT Claim Name:
: email_verified

Claim Key:
: TBD11 (180 suggested)

Claim Value Type(s):
: bool

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## gender

{:compact}
Claim Name:
: gender

Claim Description:
: End-User's defined gender. Values defined by this specification are `female` and `male`. Other values MAY be used when neither of the defined values are applicable.

JWT Claim Name:
: gender

Claim Key:
: TBD12 (181 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## birthdate

{:compact}
Claim Name:
: birthdate

Claim Description:
: End-User's birthday, represented as an [ISO8601‑1] `YYYY-MM-DD` format when all three values are provided.
The year MAY be `0000`, indicating that it is omitted.
To represent only the year, the `YYYY` format is allowed.
Note that depending on the underlying platform's date related function, providing just the year can result in an unpredictable month
and day, so the implementers need to take this factor into account to correctly process the dates.

JWT Claim Name:
: birthdate

Claim Key:
: TBD13 (182 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## zoneinfo

{:compact}
Claim Name:
: zoneinfo

Claim Description:
: String from IANA Time Zone Database {{IANA.TimeZones}} representing the End-User's time zone.

JWT Claim Name:
: zoneinfo

Claim Key:
: TBD14 (183 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## locale

{:compact}
Claim Name:
: locale

Claim Description:
: End-User's locale, represented as a BCP47 {{!RFC5646}} language tag.

JWT Claim Name:
: locale

Claim Key:
: TBD15 (184 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## phone_number

{:compact}
Claim Name:
: phone_number

Claim Description:
: End-User's preferred telephone number.

JWT Claim Name:
: phone_number

Claim Key:
: TBD16 (185 suggested)

Claim Value Type(s):
: text string

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## phone_number_verified

{:compact}
Claim Name:
: phone_number_verified

Claim Description:
: True if the End-User's phone number has been verified; otherwise false. When this Claim Value is true, this means that
the issuer of the CWT took affirmative steps to ensure that this phone number was controlled by the End-User at the time the verification
was performed. The means by which a phone number is verified is context specific, and dependent upon the trust framework
or contractual agreements within which the parties are operating. When true, the phone_number Claim MUST conform the to
syntax of the `global-number` production in {{!RFC3966}}, including any extensions.

JWT Claim Name:
: phone_number_verified

Claim Key:
: TBD17 (186 suggested)

Claim Value Type(s):
: bool

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

## address

{:compact}
Claim Name:
: address

Claim Description:
: End-User's preferred postal address.

JWT Claim Name:
: address

Claim Key:
: TBD18 (187 suggested)

Claim Value Type(s):
: map

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}


### Address Claim

To further reduce the size of this prevalent and large claim, these unsigned integer labels for its members are defined:

| Name           | Label | Type        | Description |
|----------------|-------|-------------|-------------|
| formatted      | 1     | text string | Full mailing address, formatted for display or use on a mailing label. This field MAY contain multiple lines, separated by newlines. Newlines can be represented either as a carriage return/line feed pair ("\r\n") or as a single line feed character ("\n"). |
| street_address | 2     | text string | Full street address component, which MAY include house number, street name, Post Office Box, and multi-line extended street address information. This field MAY contain multiple lines, separated by newlines. Newlines can be represented either as a carriage return/line feed pair ("\r\n") or as a single line feed character ("\n"). |
| locality       | 3     | text string | City or locality component. |
| region         | 4     | text string | State, province, prefecture, or region component. |
| postal_code    | 5     | text string | Zip code or postal code component. |
| country        | 6     | text string | Country name component. |
{: #tab-address-label title="Address labels"}

We strictly map the definition of claims in Section 5.1.1 of {{OpenID.Core}}: all the claims are optional and "formatted" can either be used instead of, or in addition to all the other fields.


## updated_at

{:compact}
Claim Name:
: updated_at

Claim Description:
: Time the End-User's information was last updated. Its value is a NumericDate as defined in Section 2 of {{!RFC8392}}.

JWT Claim Name:
: updated_at

Claim Key:
: TBD19 (188 suggested)

Claim Value Type(s):
: integer or finite floating-point number

Change Controller:
: IESG

Specification Document(s):
: Section 5.1 of {{OpenID.Core}}

# CBOR Tags and Claim Values

The requirements of {{Section 5 of RFC8392}} (CBOR Tags and Claim Values)
apply to the claims defined by this specification
and the values in the "address" claim structure.
Specifically, the values defined in this specification
MUST NOT be prefixed with any CBOR tag.

# Extensibility of Address Claim Structure

Additional members within the "address" claim structure MAY be defined and used.
Any such members that are not understood by implementations MUST be ignored.
This aligns with {{Section 3 of RFC8392}}, which states that
"... all claims that are not understood by implementations MUST be ignored".

# Omitting Absent Claims

If a claim is not used in a CWT,
that claim MUST be omitted from the CBOR object representing the claims in the CWT;
it MUST NOT be present with a null or empty string value.
This aligns with the corresponding guidance in Section 5.3.2 of {{OpenID.Core}}.

# Security Considerations

This document registers existing OpenID Connect standard claims already used in JSON Web Tokens {{?RFC7519}} for use in CBOR Web Tokens {{!RFC8392}} without changing their semantics. The Security and Privacy Considerations respectively of Sections 16 and 17 of {{OpenID.Core}} also apply.

# IANA Considerations {#iana}

IANA is requested to register the CWT claims defined in {{claims}} in the
"CBOR Web Token (CWT) Claims" registry {{IANA.CWT.Claims}}.

[[ Note to the RFC Editor:  Please remove this instruction to IANA following successful IANA registrations.

In case any of the suggested code points would have been claimed by the time the IESG approves the document for publication as an RFC, IANA is asked to assign Claim Key values from the 170-255 range.
]]

--- back

# CDDL Schema {#cddl}

The following CDDL Schema {{RFC8610}} includes example values for each item.

~~~~~~~~~~
{::include ./oidc-claims.cddl}
~~~~~~~~~~
{: #cddl-schema title="A CDDL description of each claim"}


# Acknowledgments
{:numbered="false"}

The authors would like to thank the following individuals for their
contributions to this specification:
Chris Inacio,
Rohan Mahy,
Martin Thompson,
and
David Waite.


# Document History
{: numbered="false"}

-08

* Change requested IANA range from 170-256 to 170-255
* Change "change controller" from IETF to IESG

-07

* Clarified description of omitting the year in a birthdate claim.
* Defined that values MUST NOT be prefixed by CBOR tags.
* Described extensibility of "address" claim structure.
* Prohibited including absent claims with null or empty string values.

-06

* Changed from informational to standards track.

-05

* Applied shepherd review comments by Rohan Mahy, specifically:
  - No longer say that the claim descriptions are copied verbatim.
  - Mentioned that "sub" is already registered.
  - Removed uses of the undefined terms Resource Server and OP.
  - Improved "birthdate" description.
  - Improved "phone_number_verified" description.
  - Said that floats used in "updated_at" must be finite.
  - Improved IANA Considerations wording.
  - Improved the CDDL and the examples in Appendix A.

-04

* Moved claim definitions into the body of the specification.

-03

* Defined numeric labels for address claim items.
* Copied text describing `gender` claim values from {{OpenID.Core}}.

-02

* Update descriptions of `email_verified`, `phone_number_verified`, and `birthdate` claims using text from {{OpenID.Core}}.
* Use TBDn names for CWT requested claim numbers.

-01

* Aligned terminology with OpenID Connect specification.
* Added Michael B. Jones as an editor.

-00

* Initial working group draft, based on draft-maldant-spice-oidc-cwt-02.
