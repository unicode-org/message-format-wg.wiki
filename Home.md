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

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=20240115T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:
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

**2024-01-22** https://docs.google.com/document/d/1us_qISCknZksYuusDGN-cCC6zUIhhpReZEOGPw_QtDk/edit

## NOTE WELL

The next meeting will be 15 January 2024 and is a regularly scheduled teleconference.

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


## Topic: Action Item Review
Write security considerations section (APP)
Split errors and data model from formatting (APP)

## Info Share

## Topic: Progressing to Done

The main blockers appear to be the following:
- ~~Beautification of the syntax discussion~~
- ~~What’s in a name? (Does NCName fix our woes? Go to UAX31? what?)~~
- ~~Quoting~~
- ~~Format-to-Parts~~
- ~~Spannables~~
- ~~Expression Attributes~~
- Registry and default functions
- Implementation and testing


Schedule:
1. No new LDML45 issues after 15 January.
2. All LDML45 issues resolved by end of F2F. Balloting alpha spec to occur 11 February.
3. Beta spec and registry by 11 March.
4. Can make limited changes thereafter, for issues discovered by implementers.
5. Release 10 April as part of LDML45

## Topic: Default registry and MF1 compatibility matrix

## Topic: Pattern Initial Whitespace (#610)
_Should we support whitespace before a complex message start? With what effect on simple messages?_

## Topic: Modifying Our Goals
_@macchiati is working on sending out a call for review to the wider CLDR and Unicode Member community. As part of that, he and I started to revise some of our documentation. In #609, we modify a number of our documented goals. Are we cool with these changes?_

## Topic: Testing
_@eemeli has brought us some starter tests. They are helpful, but incomplete. Let's discuss our testing approach and get volunteers to ensure we build a hearty test suite. Note that @echeran has an info share related to this._

## Topic: Allow Options on Closing Markup Placeholders
_We need to close this topic, which is the last material ABNF change under consideration._

## Topic: A name other than `:number` for plural selection
_@mihnita filed #605 about the default selector behavior of `:number` (which is identical to `:plural`). Do we want to revisit that decision?_

## Topic: MF1 formatters to **_not_** support
_In #565 @aphillips proposes that we **not** support the following functionality that is in ICU MF1._
* `spellout` (spells out numbers)
* `duration` (formats long values as a time, that is, 123456 => 34:17:36) (_who uses this?!?_)
* `choice` (deprecated by MF1)
* number skeletons, date skeletons (we previously discussed that these could be `icu:skeleton` i.e. *NOT* in the default registry)

## Topic: Active PR review
Discussion of active PRs. We will merge or reject them in the call.
The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.
Discussion of active PRs. We will merge or reject them in the call.



|  PR  |                                           Description                                          |          Recommendation         |
|:----:|:----------------------------------------------------------------------------------------------:|:-------------------------------:|
| #594 |                              Add :string as formatter and selector                             |             Discuss             |
| #593 |                               Split errors into their own section                              |              Merge              |
| #588 |                               Add security considerations section                              |              Merge              |
| #584 |                                    Add new terms to glossary                                   |        Discuss (post 45)        |
| #582 |                          Allow options on closing markup placeholders                          |             Discuss             |
| #577 | Clarify the Duplication Option Name is a data model error                                      | Merge (resolve needed)          |
| #570 | Add :date and :time aliases                                                                    | Discuss                         |
| #566 | Improve bidi isolation requirements                                                            |                                 |
| #562 | Add content-char as common root of simple-start-char, text-char, quoted-char and reserved-char | Discuss                         |
| #560 | Add a <matchSignature> for :number together with :ordinal and :plural aliases                  | Discuss                         |
| #558 | Add <when> to help select the right <match>                                                    | Discuss (separate call pending) |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review
https://github.com/unicode-org/message-format-wg/issues
Currently we have 36 open (was 38 last time).
7 are resolved-candidate and proposed for close.
6 are Agenda+ and proposed for discussion.
8 are Future (nor for this release)
21 are LDML45
8 require release triage



| Issue |  Status |                   Description                   |   Chair's Recommendation  |
|:-----:|:-------:|:-----------------------------------------------:|:-------------------------:|
| #579  | Agenda+ | Security considerations section                 | Close (addressed by #588) |
| #547  | Agenda+ | Consider syntax of reserved-statement some more | Close (obsolete?)         |
| #519  | Agenda+ | Name syntax should align with XML               | Close (obsolete?)         |
| #433  | Agenda+ | How to name string-match selector               | Discuss                   |
| #408  | Agenda+ | Validate runtime types through the registry     | Discuss                   |
| #407  | Agenda+ | Are regexes good enough to validate literals?   | Discuss                   |

## Topic: AOB?


