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

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=202300904T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:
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

**2023-09-04** https://docs.google.com/document/d/1FHGbWMaNjNPugF3f7Rg2DPwvCwqEtKHy9NRf_yb9keM/edit

## NOTE WELL

The next call will be Monday 04 September 2023.  This will be an abbreviated call with a focus of preparing for F2F.

_This is US Labor Day_

There will be no call on 11 September. We will meet face-to-face in Seville, Spain, later in that week.

***This is a regularly scheduled session***

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


### Topic: Agenda Review


### Topic: Info Share


### Topic: Action Item Review



## Topic: Active PR review

Discussion of active PRs. We will merge or reject them in the call.

The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

Discussion of active PRs. We will merge or reject them in the call.

| PR   | Description | Recommendation |
|------|-------------|----------------|
| #466 | Bringing spec description in sync with the abnf | Discuss |
| #465 | Explain why we use `\|` and not `"` and `'` | Merge with edits |
| #463 | Add design doc for formatted parts | Discuss |
| #462 | Specify pattern resolution behavior for patterns with syntax errors | Discuss |
| #458 | **Design doc** Expression attributes | Discuss |
| #457 | **Design doc** Add capabilities for built-in functions | Discuss |
| #456 | Allow expressions without annotations to choose a function | Discuss |
| #450 | Define \@attributes on expressions | Blocked by #458 |
| #448 | Exploration: sigils in expressions | Explore |
| #440 | Do not use variable rule within declaration | Discuss |
| #438 | Add details to "Missing Selector Annotation error" | Discuss |
| #414 | Use `”` or `’` instead of `\|` for literals (This is a change to WG consensus) | Reject |
| #402 | Require variable names to be globally unique | Blocked |
| #399 | Add negative-start rule | Blocked |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review

* https://github.com/unicode-org/message-format-wg/issues

Currently we have 72 open (was 70 last time).
* 0 are `resolved-candidate` and proposed for close.
* 5 are `Agenda+` and proposed for discussion.


| Issue | Status | Description | Chair's Recommendation |
|-------|--------|-------------|----------------|
| #446 | Agenda+ | Reconsider using `text` for `private-use` and `reserved` | Discuss |
| #425 | Agenda+ | Selection method expectations | See below |
| #376 | Agenda+ | Allow constraints on arguments | Discuss |
| #375 | Agenda+ | What's left to discuss on markup? | See below |
| #361 | Agenda+ | What does "backward-compatible with MF1" really mean? | Assign for documentation (not for spec) |
| (#272)[https://github.com/unicode-org/message-format-wg/issues/272] | blocker-candidate | decide on formatting to something other than text | discuss (important!) |

### Topic: Design Review: Capabilities for built-in functions
- See #457

### Topic: Do not use variable rule outside declaration
- #440

### Topic: Hitting our date: getting to done by the end of the year

### Topic: Design Review: Expression Attribute design discussion
- See #458

### Topic: Allowing expressions without annotations to dynamically choose a function
- #456

## Topic: AOB?


