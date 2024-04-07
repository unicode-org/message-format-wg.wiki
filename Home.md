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

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=20240408T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:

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

**2024-04-08** _Regular Teleconference_ https://docs.google.com/document/d/1vBJRMKhKgmTqTeP-xoUEuhOqeH64AzW4mWx4qrElSZE/edit

## NOTE WELL

The next meeting will be 8 April 2024 and is a **_Regular WG Teleconference_** call.

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


## Topic: Action Item Review



## Info Share

## Topic: Progressing to Done

The final spec for Tech Preview is due 9 April.


## Topic: Active PR review
Discussion of active PRs. We will merge or reject them in the call.
The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.
Discussion of active PRs. We will merge or reject them in the call.

|  PR  |                                    Description                                    |          Recommendation         |
|:----:|:---------------------------------------------------------------------------------:|:-------------------------------:|
| #762 | Remove registry.dtd and registry.xml from Tech Preview                            | Merge                           |
| #761 | Tests for invalid number literals                                                 | Merge                           |
| #760 | Remove expected output from date/time formatter tests                             | Merge (but discuss)             |
| #757 | Tech Preview Blog Post                                                            | Merge                           |
| #755 | [DESIGN] Effect of selectors on placeholders                                      | Not ready                       |
| #754 | [DESIGN] Bidi usability                                                           | Merge                           |
| #753 | Add design doc on function composition                                            | Discuss                         |
| #745 | A few proposed tweaks…                                                            | Discuss                         |
| #744 | Fix design doc                                                                    | Merge                           |
| #743 | Collapse all escapes                                                              | Future?                         |
| #741 | Define non-negative integer option                                                | Discuss                         |
| #740 | Remove tests…                                                                     | Close                           |
| #731 | Disallow whitespace as the first character of reserved-body in reserved-statement | Merge, update text PR to follow |
| #728 | Add "resolved values" section to formatting                                       | Discuss                         |
| #719 | Remove references to "RangeError" in tests                                        | Merge                           |
| #704 | Address #703: make syntax/data model fallback clear                               | LDML46                          |
| #673 | Fix whitespace conformance to match UAX31                                         | Discuss                         |
| #646 | Update spec as if PR #645 were accepted                                           | LDML46                          |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review
https://github.com/unicode-org/message-format-wg/issues

Currently we have 56 open (was 53 last time).
- 14 are Preview-Feedback
- 0 are resolve-candidate and proposed for close.
- 1 is Agenda+ and proposed for discussion.
- 29 are Future or LDML46
- 9 are LDML45


| Issue |                  Description                  |         Recommendation         |
|:-----:|:---------------------------------------------:|:------------------------------:|
| #706  | We needs a list of possible error codes       | Discuss                        |
| #626  | Fix “function resolution” to handle selectors | Discuss (propose moving to 46) |
| #589  | Consider forbidding pass-through .local       | Discuss (propose reject)       |

## Topic: AOB?


