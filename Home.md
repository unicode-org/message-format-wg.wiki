## MessageFormat Working Group

Welcome to the home page for the MessageFormat Working Group, a subgroup of the [Unicode CLDR-TC](https://unicode.org/cldr).

## Charter

The Message Format Working Group (MFWG) is tasked with developing an industry standard for the representation of localizable message strings to be a successor to ICU MessageFormat. MFWG will recommend how to remove redundancies, make the syntax more usable, and support more complex features, such as gender, inflections, and speech. MFWG will also consider the integration of the new standard with programming environments, including, but not limited to, ICU, DOM, and ECMAScript, and with localization platform interchange. The output of MFWG will be a specification for the new syntax, which is expected to be on track to become a Unicode Technical Standard.

## Joining

We are open to professionals in the I18N/L10N industry to participate in our working group!  To join:

1. Apply to join our [mailing list](https://groups.google.com/a/chromium.org/forum/#!forum/message-format-wg)
2. Watch this repository (use the "Watch" button in the upper right corner)

---

# Meeting Agenda

This is the agenda document for upcoming calls of the MessageFormat subcommittee. We normally meet _weekly_ 
on Mondays at 9:30 Pacific (`America/Los_Angeles`). This is currently UTC+7. 

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=202400610T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:

* 2024-07-22 HGO
* 2024-07-15 LCA, USA
* 2024-07-08 MIH
* 2024-07-01 TIM
* 2024-06-24 STA
* 2024-06-17 ECH
* 2024-06-10 n/a
* 2024-06-03 MRR
* 2024-05-20 MIH
* 2024-05-13 USA, TIM, ECH
* 2024-05-06 TIM, ECH
* 2024-04-29 ECH
* 2024-04-22 MRR
* 2024-04-15 MIH
* 2024-04-08 MRR
* 2024-03-25 TIM
* 2024-03-18 MIH
* 2024-03-04 RGN
* 2024-02-26 ECH
* 2024-02-xx everyone
* 2024-02-12 MIH
* 2024-02-05 SCA
* 2024-01-29 TIM
* 2024-01-22 STA
* 2024-01-15 MIH
* 2024-01-08 SCA
(removing pre-2024 history)

## Notes Document for The Upcoming Call

**2024-07-29** _Regular Teleconference_ https://docs.google.com/document/d/1d8Kf180C9XAg9NcrV7peODARkdTKifNfhW6-u1h5GNw/edit

## NOTE WELL

The next meeting will be 29 July 2024 and is a **_Regular WG Teleconference_** call.

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


## Topic: Action Item Review


## Info Share

## Topic: Tech Preview

Let’s review the Task List:
- https://github.com/unicode-org/message-format-wg/wiki/Things-That-Need-Doing

## Specific for 2024-07-29

### Topic: F2F Survey and planning (#835)

### Topic: Leading whitespace on complex patterns (#809)

### Topic: Contextual Options vs. Expression Attributes (#780)

### Topic: Selection-declaration (#824)


## Topic: Active PR review
Discussion of active PRs. We will merge or reject them in the call.
The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.
Discussion of active PRs. We will merge or reject them in the call.

|  PR  |                                  Description                                  |      Recommendation      |
|:----:|:-----------------------------------------------------------------------------:|:------------------------:|
| #834 | Update the stability policy                                                   | Discuss                  |
| #829 | Do not promise stability with all options                                     | Discuss                  |
| #824 | Select “Match on variables instead of expressions” for selection-declarations | Discuss (Agenda+)        |
| #823 | Define function composition for :number and :integer values                   | Discuss                  |
| #816 | Refine error handling text                                                    | Discuss                  |
| #814 | Define function composition for date/time values                              | Discuss                  |
| #813 | Default to long rather than short dateStyle                                   | Discuss                  |
| #811 | DESIGN: Implement non-strict bidi                                             | Not Ready                |
| #806 | DESIGN: Add alternative designs to the design doc on function composition     | Discuss                  |
| #804 | Error handling                                                                | Discuss                  |
| #799 | Unify input and local declarations in model                                   | Merge                    |
| #798 | Define function composition for :string values                                | Discuss                  |
| #795 | Fix #782: give implementations more flexibility in error handling             | Blocked by #804          |
| #780 | Add contextual options to expression-attributes design document               | Discuss                  |
| #728 | Add "resolved values" section to formatting                                   | Blocked by #806 and #798 |
| #673 | Fix whitespace conformance to match UAX31                                     | Discuss                  |
| #646 | Update spec as if PR #645 were accepted                                       | Discuss                  |
| #634 | Design doc to capture registry maintenance                                    | Discuss                  |
| #616 | Add docs/design etc.                                                          | Discuss (Reject?)        |
| #584 | Add new terms to glossary                                                     | Discuss                  |
| #558 | Add <when> to help select the right <match>                                   | Obsolete                 |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.


## Topic: Open Issue Review
https://github.com/unicode-org/message-format-wg/issues

Currently we have 61 open (was 62 last time).
- 16 are Preview-Feedback
- 0 are resolve-candidate and proposed for close.
- 0 are Agenda+ and proposed for discussion.
- 3 are LDML45


| Issue |                  Description                  |         Recommendation         |
|:-----:|:---------------------------------------------:|:------------------------------:|
|   |  |          |

## Topic: Design Status

What is the status of our various design docs?

| Doc                                                                                                                           | Description                                                                                                      | Status            |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------- |
| [bidi-usability](https://github.com/unicode-org/message-format-wg/blob/main/exploration/bidi-usability.md)                    | Manage bidi isolation                                                                                            | Proposed, Discuss |
| [dataflow-composability](https://github.com/unicode-org/message-format-wg/blob/main/exploration/dataflow-composability.md)    | Custom formatting functions should be able to inspect the raw value and formatting options of their arguments.   | Proposed          |
| [expression-attributes](https://github.com/unicode-org/message-format-wg/blob/main/exploration/expression-attributes.md)      | Define how attributes may be attached to expressions                                                             | Proposed          |
| [function-composition](https://github.com/unicode-org/message-format-wg/blob/main/exploration/function-composition-part-1.md) | The objective of this design document is not to make a concrete proposal, but rather to explore a problem space. | Proposed          |
| [selection-declaration](https://github.com/unicode-org/message-format-wg/blob/main/exploration/selection-declaration.md)      | Define what effect (if any) the annotation of a selector has on subsequence placeholders                         | Proposed          |

<details>
<summary>Closed design documents</summary>

| Doc                                    | Description                                                                                                                              | Status       |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| beauty-contest                         | Choose between syntax options                                                                                                            | Obsolete     |
| syntax-exploration-2                   | Balloting of the revised syntax used in the Tech Preview                                                                                 | Obsolete     |
| variants                               | A collection of message examples which require a branching logic to handle grammatical variations                                        | Obsolete     |
| formatted-parts                        | Define how format-to-parts works                                                                                                         | NOT accepted |
| code-mode-introducer                   | Choose the pattern for complex messages                                                                                                  | Accepted     |
| builtin-registry-capabilities          | Tech Preview default registry definition                                                                                                 | Accepted     |
| data-driven-tests                      | Capture the planned approach for the test suite                                                                                          | Accepted     |
| default-registry-and-mf1-compatibility | Define the functions necessary for the tech preview                                                                                      | Accepted     |
| delimiting-variant-patterns            | Balloting of complex message handling                                                                                                    | Accepted     |
| error-handling                         | Decide whether and what implementations do after a runtime error                                                                         | Accepted     |
| exact-match-selector-options           | Choose the name for the “exact match” selector function (this is `:string`)                                                              | Accepted     |
| number-selection                       | Define how selection on numbers happens                                                                                                  | Accepted     |
| open-close-placeholders                | Describe the use cases and requirements for placeholders that enclose parts of a pattern                                                 | Accepted     |
| overriding-extending-namespacing       | Defines how externally-authored functions can appear in a message; how externally authored options can appear; and effect of namespacing | Accepted     |
| pattern-exterior-whitespace            | Specify how whitespace inside of a pattern (at the start/end) works                                                                      | Accepted     |
| quoted-literals                        | Document the rationale for including quoted literals in MF and for choosing the \| as the quote symbol                                   | Accepted     |
| string-selection-formatting            | Define how selection and formatting of string values takes place.                                                                        | Accepted     |
| variable-mutability                    | Describe how variables are named and how externally passed variables and internally defined variables interact                           | Accepted     |

</details>


## Topic: AOB?


