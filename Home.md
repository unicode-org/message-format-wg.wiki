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

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=20240214T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:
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

**2024-02-13** _Face to Face_ https://docs.google.com/document/d/1NSeimrSFzuKxne7BHmuo4Nseusa1Gfoif0fBdbF2obU/edit

**2024-02-14** _Face to Face_ https://docs.google.com/document/d/1f2l5J5G8HS42JSO_uu1E_XozrrsnOnduQhZT1_B7obc/edit

## NOTE WELL

The next meeting will be 14 February 2024 and is a **_Virtual Face-to-Face_** call.

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


## Topic: Action Item Review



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


## Topic: Testing


## Topic: Allow Options on Closing Markup Placeholders

## Topic: Should we require “*” if the variant keys exhaust all possibilities (#603)


## Topic: Type validation in the registry (#408) and using regex to validate literals (#407)

## Topic: Move design docs around (#616)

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


|  PR  |                                  Description                                  |         Recommendation         |
|:----:|:-----------------------------------------------------------------------------:|:------------------------------:|
| #618 |                       Clean up MF1 compatibility matrix                       |              Merge             |
| #616 |                     Add docs/design with accepted/rejected                    |             Discuss            |
| #584 |                           Add new terms to glossary                           |             Future             |
| #582 |                  Allow options on closing markup placeholders                 |             Discuss            |
| #570 | Add :date and :time aliases                                                   | Discuss                        |
| #560 | Add a <matchSignature> for :number together with :ordinal and :plural aliases | Discuss                        |
| #558 | Add <when> to help select the right <match>                                   | Future (separate call pending) |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review
https://github.com/unicode-org/message-format-wg/issues

Currently we have 29 open (was 36 last time).
- 3 are resolved-candidate and proposed for close.
- 6 are Agenda+ and proposed for discussion.
- 12 are Future (nor for this release)
- 14 are LDML45
- 2 require release triage (#598, #561)


| Issue |                    Status                   |                            Description                            |                                Chair's Recommendation                                |
|:-----:|:-------------------------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------------------------:|
| #603  | Agenda+                                     | We should not require * if variant keys exhaust all possibilities | Discuss                                                                              |
| #598  | Agenda+                                     | Reserved locally declared patterns                                | Discuss (recommend out-of-scope and nudge Unicode to make message-resource official) |
| #565  | Agenda+                                     | Missing MF1 functionality to consider for MF2                     | Discuss                                                                              |
| #561  | Agenda+                                     | Extending the registry is not defined and difficult               | Triage (recommend Future)                                                            |
| #408  | Agenda+                                     | Validate runtime types through the registry                       | Discuss                                                                              |
| #407  | Agenda+                                     | Are regexes good enough to validate literals?                     | Discuss                                                                              |
| #558  | Add <when> to help select the right <match> | Future (separate call pending)                                    |                                                                                      |

## Topic: AOB?


