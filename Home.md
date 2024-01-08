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

**2024-01-08** https://docs.google.com/document/d/1d7jJI4sk9fPvMaDVNNMLsCwrAJfh3ndD-e5bklkFBmw/edit

## NOTE WELL

The next meeting will be 08 January 2024 and is a regularly scheduled teleconference.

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
- ~~Format-to-Parts~~
- Spannables
- Expression Attributes
- Registry and default functions
- Implementation and testing

Official Schedule:
1. No new LDML45 issues after 15 January.
2. All LDML45 issues resolved by end of F2F. Balloting alpha spec to occur 11 February.
3. Beta spec and registry by 11 March.
4. Can make limited changes thereafter, for issues discovered by implementers.
5. Release 10 April as part of LDML45

## Topic: Spannables
_Resolve questions about the spec implementation_


## Topic: Expression Attributes
_In or out for 2.0?_

## Topic: XLIFF compatibility

## Topic: Default registry and MF1 compatibility matrix
See PR #564

## Topic: Active PR review

Discussion of active PRs. We will merge or reject them in the call.
The recommendation "discuss" is to ensure there is WG consensus before merging. 
The recommendation "merge with edits" is to merge once existing comments have been addressed.
Discussion of active PRs. We will merge or reject them in the call.


|  PR  |                                           Description                                          |        Recommendation       | Comment |
|:----:|:----------------------------------------------------------------------------------------------:|:---------------------------:|---------|
| #580 | Add missing Forward Reference data model error                                                 | Discuss                     |         |
| #577 | Clarify that Duplicate Option Name is a data model error                                       | Discuss                     |         |
| #576 | Forbid the logo as a valid expression                                                          | Merge                       |         |
| #574 | Add markup as designed                                                                         | Merge                       |         |
| #570 | Add :date and :time aliases                                                                    | Discuss                     |         |
| #566 | Improve bidi isolation requirements                                                            | Discuss                     |         |
| #564 | (Design) Default registry and MF1 compatibility matrix                                         | Discuss                     |         |
| #562 | Add content-char as common root of simple-start-char, text-char, quoted-char and reserved-char | Discuss                     |         |
| #560 | Add a <matchSIgnature> for :number, together with :ordinal and :plural aliases                 | Discuss                     |         |
| #558 | Add <when> to help select the right <match>                                                    | Discuss                     |         |
| #502 | Make option values options, defaulting to true                                                 | Discuss                     |         |
| #450 | Define @attributes on expressions                                                              | Discuss (with #473)         |         |
| #438 | Add details to “Missing Selector Annotation error” section                                     | Close (per 2023-12-11 call) |         |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review

https://github.com/unicode-org/message-format-wg/issues
Currently we have 38 open (was 46 last time).
5 are resolved-candidate and proposed for close.
6 are Agenda+ and proposed for discussion.

| Issue |           Status           |               Description              |   Chair's Recommendation   |
|:-----:|:--------------------------:|:--------------------------------------:|:--------------------------:|
| #579  | Agenda+                    | Security considerations section        | Discuss                    |
| #547  | Agenda+                    | Consider reserve syntax some more      | Discuss                    |
| #537  | Agenda+                    | [Discussion] {{Spannables}}            | Discuss                    |
| #519  | Agenda+                    | Name syntax should align with XML      | Close (waiting on PR #574) |
| #376  | Agenda+                    | Allow constraints on arguments         | Reject                     |
| #169  | Agenda+, resolve-candidate | Clarifications needed on XLIFF mapping | Close (discuss)            |

## Topic: AOB?


