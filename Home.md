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

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=20231009T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:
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

**2023-11-06** https://docs.google.com/document/d/1Sx3t-MWWn5RgUHpOOpwzC5HBmjKJpAG85NOfUxCDCtE/edit

## NOTE WELL

The next meeting will be 6 November 2023 and is a regularly scheduled teleconference.

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


### Topic: Agenda Review


### Topic: Info Share


### Topic: Action Item Review


## Topic: Undelimited Patterns Decision

_We will review the results of the balloting_

[Ballot](https://github.com/unicode-org/message-format-wg/issues/505)

```
Round #1:

3 candidates and 20 ballots.

Number of first votes per candidate:
"1 Always quote": 11
"3 Permit quote": 5
"4 Quote whitespace": 4

"1 Always quote" has the highest number of votes with 11 votes (55.00%)
"4 Quote whitespace" has the lowest number of votes with 4 votes (20.00%)

"1 Always quote" won!
```

## Topic: Beautification of the Syntax

## Topic: Allow option values to be optional, defaulting to true

_Discuss #502_



## Topic: Active PR review

Discussion of active PRs. We will merge or reject them in the call.

The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

Discussion of active PRs. We will merge or reject them in the call.

|  PR  |                                Description                               |                                         Recommendation                                        |
|:----:|:------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| #511 | Clarify declaration immutability | Merge |
| #502 | (Design) Make option values optional, defaulting to true                 | Discuss |
| #495 | Data driven tests proposal                                               | Merge    |
| #483 | Allow colon in name-start, matching XML-Name                             | Discuss  |
| #477 | (Design) Document the design of quoted literals                          | Merge (accepted) Waiting on @stasm                                          |
| #475 | (Design) Extending functions, options, namespacing                       | Discuss                                                                              |
| #473 | (Design) Expand and accept expression attribute design                   | Discuss                                                                              |
| #471 | (Design) Number selection                                                | Discuss                                                                              |
| #470 | (Design) Open/Close expressions                                          | Discuss (affected by F2F consensus)                                                           |
| #463 | (Design) Format to parts                                                 | Merge                                                                                         |
| #450 | Define @attributes on expressions                                        | Blocked by #458                                                                               |
| #440 | Do not use variable rule within declaration                              | Reject (obsolete?)                                                                            |
| #438 | Add details to "Missing Selector Annotation error"                       | Discuss                                                                                       |
| #414 | Use ” or ’ instead of \| for literals (This is a change to WG consensus) | Reject                                                                                        |
| #399 | Add negative-start rule                                                  | Blocked                                                                                       |
* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review

* https://github.com/unicode-org/message-format-wg/issues

Currently we have 59 open (was 59 last time).
* 0 are `resolved-candidate` and proposed for close.
* 5 are `Agenda+` and proposed for discussion.


| Issue |  Status |                      Description                      |                            Chair's Recommendation                            |
|:-----:|:-------:|:-----------------------------------------------------:|:----------------------------------------------------------------------------:|
| #512  | New     | Document the introduction to text-first mode          | Low priority.                                                                |
| #507  | New     | Discussion thread for delimiting pattern boundaries.  | Resolve                                                                      |
| #505  | New     | BALLOT                                                | Resolve                                                                      |
| #501  | New     | Adopt RFC7405 (case sensitive support in ABNF)        | Accept                                                                       |
| #498  | New     | Consider U+3000 as foldable whitespace                | Need to discuss the definition of syntax whitespace and whether to expand it |
| #425  | Agenda+ | Selection method expectations                         |                                                                              |
| #376  | Agenda+ | Allow constraints on arguments                        |                                                                              |
| #375  | Agenda+ | What’s left to discuss on markup?                     | Addressed by #470                                                            |
| #361  | Agenda+ | What does “backward-compatible with MF1” really mean? | Resolve                                                                      |


## Topic: AOB?


