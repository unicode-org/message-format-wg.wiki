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

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=20231127T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:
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
* 2023-08-28 TIM
* 2023-08-21 MRR
* 2023-08-14 MIH
* 2023-08-07 MRR
* 2023-07-24 USA
* 2023-07-10 ECH, CMD
* 2023-07-03 STA
* 2023-06-19 TIM
* 2023-06-05 RGN
* 2023-05-22 ECH
* 2023-05-08 MIH
* 2023-04-24 SCL
* 2023-04-10 TIM
* 2023-03-31 ECH, APP
* 2023-03-27 STA
* 2023-03-13 ECH
* 2023-03-06 SCL
* 2023-02-27 MIH
* 2023-02-13 MOC, SLC, ECH
* 2023-02-06 RGN, ECH
* 2023-01-23 STA, ECH

## Notes Document for The Upcoming Call

**2023-12-11** https://docs.google.com/document/d/1OTH25mGnZN2LgXDw6iXPapk8lvAzVVjQN3XkL-tIzG0/edit

## NOTE WELL

The next meeting will be 18 December 2023 and is a regularly scheduled teleconference.

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


## Topic: Agenda Review
## Topic: Info Share

## Topic: Action Item Review
## Face-to-Face update and logistics
## Topic: Progressing to Done

The main blockers appear to be the following:
- ~~Beautification of the syntax discussion~~
- ~~What’s in a name? (Does NCName fix our woes? Go to UAX31? what?)~~
- ~~Quoting~~
- Spannables
- ~~Format-to-Parts~~
- Expression Attributes
- Registry and default functions
- Implementation and testing

Proposed schedule:
1. No new LDML45 issues after 15 January.
2. All LDML45 issues resolved by end of F2F. Balloting alpha spec to occur 11 February.
3. Beta spec and registry by 11 March.
4. Can make limited changes thereafter, for issues discovered by implementers.
5. Release 10 April as part of LDML45

## Topic: Spannables
_Can we resolve on hash-and-slash?_
_What syntax do we use for standalone?_

## Topic: U+3000 as foldable whitespace (Issue #498)
_Let's briefly discuss this_

## Topic: Expression Attributes
_In or out for 2.0?_

## Topic: XLIFF compatibility

## Topic: Stability policy relaxation
See Issue #586

## Topic: Default registry and MF1 compatibility matrix
See PR #564

## Topic: Active PR review

Discussion of active PRs. We will merge or reject them in the call.
The recommendation "discuss" is to ensure there is WG consensus before merging. 
The recommendation "merge with edits" is to merge once existing comments have been addressed.
Discussion of active PRs. We will merge or reject them in the call.


|  PR  |                                   Description                                   | Recommendation |                  Chair's Recommendation                 |
|:----:|:-------------------------------------------------------------------------------:|:--------------:|:-------------------------------------------------------:|
| #558 | Add <when> to help select the right <match>                                     | Discuss        | Approve making reserved declaration only                |
| #557 | (Design) Exact Match Selector Options                                           | Discuss        |                                                         |
| #545 | Formatting: Don’t remove unresolved options from the map passed to the function | Discuss        | Close as part of #518/519 discussion above              |
| #542 | (Design) Document the open questions around standalone markup                   | Merge          | See above                                               |
| #541 | Accept open/close design doc                                                    | Merge          | Close in favor of specific issues                       |
| #533 | Include input & option descriptions as data in registry                         | Discuss        | Reject                                                  |
| #502 | Make option values optional, defaulting to true                                 | Discuss        | Close (we have a design document and discussion thread) |
| #473 | Expand expression attributes proposal                                           | Discuss        |                                                         |
| #471 | (Design) Number Selection                                                       | Merge          |                                                         |
| #450 | Define @attributes on expressions                                               | Discuss        |                                                         |
| #438 | Add details to “Missing Selector Annotation error” section                      | Needs work?    |                                                         |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review

https://github.com/unicode-org/message-format-wg/issues
Currently we have 62 open (was 62 last time).
7 are resolved-candidate and proposed for close.
3 are Agenda+ and proposed for discussion.



| Issue |           Status           |            Description            |                  Chair's Recommendation                 |
|:-----:|:--------------------------:|:---------------------------------:|:-------------------------------------------------------:|
| #547  | Agenda+                    | Consider reserve syntax some more | Approve making reserved declaration only                |
| #537  | Agenda+                    | [Discussion] {{Spannables}}       |                                                         |
| #519  | Agenda+                    | Name syntax should align with XML | Close as part of #518/519 discussion above              |
| #425  | Agenda+, resolve-candidate | Selection method expectations     | Close in favor of specific issues                       |
| #376  | Agenda+                    | Allow constraints on arguments    | Reject                                                  |
| #375  | Agenda+                    | What’s left to discuss on markup? | Close (we have a design document and discussion thread) |
| #169  | Agenda+, resolve-candidate | Clarifications needed on XLIFF m  | Close (discuss)                                         |

## Topic: AOB?


