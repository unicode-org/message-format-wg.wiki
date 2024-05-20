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

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=202400513T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:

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
* 2023-12-18 ECH, MED
* 2023-12-11 SCA
* 2023-12-04 RGN
* 2023-11-27 ECH
* 2023-11-20 TIM
* 2023-11-15 MRR
* 2023-11-06 STA
* 2023-10-30 MRR
* 2023-10-23 MIH
* 2023-10-16 USA
* 2023-10-09 MRR
* 2023-10-02 ECH
* 2023-09-25 STA
* 2023-09-18 SCA
* 2023-09-04 USA
(removing pre-September history)

## Notes Document for The Upcoming Call

**2024-05-20** _Regular Teleconference_ https://docs.google.com/document/d/1aCVvXPfkXIBNOueTiFBNftCXI4LcwaQgSq12qRPLnx0/edit

## NOTE WELL

The next meeting will be 20 May 2024 and is a **_Regular WG Teleconference_** call.

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


## Topic: Action Item Review



## Info Share

## Topic: Tech Preview
We are now in the Tech Preview period.
- `LDML45-Tech-Preview` branch created
- release created

## Adding a new test schema (#767)

## Planning for v46 work


## Topic: Active PR review
Discussion of active PRs. We will merge or reject them in the call.
The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.
Discussion of active PRs. We will merge or reject them in the call.

|              PR             |                                                   Description                                                  |              Recommendation             |
|:---------------------------:|:--------------------------------------------------------------------------------------------------------------:|:---------------------------------------:|
| #795                        | Fix #782: give implementations more flexibility in error handling                                              | Discuss                                 |
| #794                        | Update readme with list of normative changes during TP                                                         | Merge                                   |
| #793                        | Recommend not escaping all the things                                                                          | Merge                                   |
| #792                        | [DESIGN] Add user stories / build-out expression attributes                                                    | Discuss (Merge)                         |
| #791                        | Update design docs and their status                                                                            | Merge                                   |
| #780                        | [DESIGN] Contextual options in the `u:` namespace                                                              | Discuss                                 |
| #753                        | Add design doc on function composition                                                                         | Discuss                                 |
| #744                        | Fix design doc                                                                                                 | Merge (approved, waiting on bearfriend) |
| #728                        | Add "resolved values" section to formatting                                                                    | Discuss                                 |
| #673                        | Fix whitespace conformance to match UAX31                                                                      | Discuss; related to 781                 |
| #646                        | Update spec as if PR #645 were accepted                                                                        | Depends on 645                          |
| #645                        | Add design doc for dataflow for composability                                                                  | Merge design doc to enable discussion   |
| #634                        | Design doc to capture registry maintenance                                                                     | Discuss                                 |
| #616                        | Add docs/design etc.                                                                                           | Discuss (Reject?)                       |
| #584                        | Add new terms to glossary                                                                                      | Discuss                                 |
| #558                        | Add &lt;when&gt; to help select the right &lt;match&gt;                                                        | Depends on registry changes             |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review
https://github.com/unicode-org/message-format-wg/issues

Currently we have 55 open (was 56 last time).
- 14 are Preview-Feedback
- 0 are resolve-candidate and proposed for close.
- 0 are Agenda+ and proposed for discussion.
- 3 are LDML45


| Issue |                  Description                  |         Recommendation         |
|:-----:|:---------------------------------------------:|:------------------------------:|
| #738  | Is it an error to pass a bad option to a function? | Addressed by #774         |

## Topic: Design Status

What is the status of our various design docs?

|                   Doc                  |                                                                Description                                                               |       Status      |
|:--------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|
| beauty-contest                         | Choose between syntax options                                                                                                            | Closed - obsolete |
| bidi-usability                         | Manage bidi isolation                                                                                                                    | Proposed          |
| builtin-registry-capabilities          | Tech Preview default registry definition                                                                                                 | Accepted          |
| code-mode-introducer                   | Choose the pattern for complex messages                                                                                                  | Accepted (*)      |
| data-driven-tests                      | Capture the planned approach for the test suite                                                                                          | Proposed          |
| dataflow-composability                 | Define how functions can consume results from other functions (composition) | Proposed |
| default-registry-and-mf1-compatibility | Define the functions necessary for the tech preview                                                                                      | Accepted          |
| delimiting-variant-patterns            | Balloting of complex message handling                                                                                                    | Accepted          |
| exact-match-selector-options           | Choose the name for the “exact match” selector function (this is `:string`)                                                              | Accepted          |
| expression-attributes                  | Define how attributes may be attached to expressions                                                                                     | Proposed          |
| formatted-parts                        | Define how format-to-parts works                                                                                                         | NOT accepted      |
| function-composition-part-1            | Provide background for specifying the meaning of function composition | Proposed |
| number-selection                       | Define how selection on numbers happens                                                                                                  | Accepted          |
| open-close-placeholders                | Describe the use cases and requirements for placeholders that enclose parts of a pattern                                                 | Accepted          |
| overriding-extending-namespacing       | Defines how externally-authored functions can appear in a message; how externally authored options can appear; and effect of namespacing | Accepted          |
| pattern-exterior-whitespace            | Specify how whitespace inside of a pattern (at the start/end) works                                                                      | Accepted          |
| quoted-literals                        | Document the rationale for including quoted literals in MF and for choosing the \| as the quote symbol                                   | Accepted (*)      |
| selection-declaration                  | Define what effect (if any) the annotation of a selector has on subsequence placeholders                                                 | Proposed          |
| selection-matching-options             | Discussion doc used in choosing the type of matching used                                                                                | Obsolete          |
| string-selection-formatting            | Define how selection and formatting of string values takes place.                                                                        | Accepted          |
| syntax-exploration-2                   | Balloting of the revised syntax used in the Tech Preview                                                                                 | Obsolete          |
| variable-mutability                    | Describe how variables are named and how externally passed variables and internally defined variables interact                           | Accepted          |
| variants                               | A collection of message examples which require a branching logic to handle grammatical variations                                        | Obsolete          |

## Topic: AOB?


