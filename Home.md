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

See [here](https://www.timeanddate.com/worldclock/converter.html?iso=20230814T163000&p1=224&p2=248&p3=136&p4=179&p5=33&p6=101&p7=268) for your local time.

Information on joining calls is found in the calendar invite.

## Scribe

This block reserved for scribe rotation.

Recent scribes:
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

**2023-08-14** https://docs.google.com/document/d/1jbtfnlk7W0egNoFA4UCDJEoBcy2aFNFqw95lQ6LrSyI/edit

## NOTE WELL

The next call will be Monday 14 August 2023. 

***This is a regularly scheduled session***

## Homework


## Agenda

To request that the chair add an _issue_ to the agenda, add the label `Agenda+`
To request that the chair add an agenda item, send email to the message-format-wg group email.


### Topic: Agenda Review


### Topic: Info Share


### Topic: Action Item Review

* [ ] APP: provide pro/con comparison for immutability/namespacing discussion


## Topic: Active PR review

Discussion of active PRs. We will merge or reject them in the call.

The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

Discussion of active PRs. We will merge or reject them in the call.

| PR   | Description | Recommendation |
|------|-------------|----------------|
| #448 | Exploration: sigils in expressions | Explore |
| #447 | Bringing the spec description in sync with the abnf | Pending |
| #440 | Do not use variable rule within declaration | Discuss |
| #438 | Add details to "Missing Selector Annotation error" | Discuss |
| #435 | (registry.dtd) Rename pattern to validationRule | Discuss |
| #432 | Simplify MatchSelectorKeys() arguments | Merge |
| #414 | Use `”` or `’` instead of `\|` for literals (This is a change to WG consensus) | Discuss |
| #412 | Replace (literal / variable) with operand in definition of option | Discuss |
| #402 | Require variable names to be globally unique | Blocked |
| #399 | Add negative-start rule | Blocked |

* The recommendation "discuss" is to ensure there is WG consensus before merging. The recommendation "merge with edits" is to merge once existing comments have been addressed.

## Topic: Open Issue Review

* https://github.com/unicode-org/message-format-wg/issues

Currently we have 70 open (was 72 last time).
* 0 are `resolved-candidate` and proposed for close.
* 6 are `Agenda+` and proposed for discussion.


| Issue | Status | Description | Chair's Recommendation |
|-------|--------|-------------|----------------|
| #446 | Agenda+ | Reconsider using `text` for `private-use` and `reserved` | Discuss |
| #426 | Agenda+ | How to express expression locale? | Discuss |
| #425 | Agenda+ | Selection method expectations | See below |
| #376 | Agenda+ | Allow constraints on arguments | Discuss |
| #375 | Agenda+ | What's left to discuss on markup? | See below |
| #361 | Agenda+ | What does "backward-compatible with MF1" really mean? | Assign for documentation (not for spec) |
| (#272)[https://github.com/unicode-org/message-format-wg/issues/272] | blocker-candidate | decide on formatting to something other than text | discuss (important!) |

_Synopsis of #425_: This has a really long thread. There is a subsidiary issue (#433) about what we name the default selector (`:string`, `:select`, or `:equals`). A key issue in this thread is whether formatters can also be selectors and, if so, what the default selector is for a given function (e.g. is the default for `:number` the equivalent of `:plural`). We previously settled that selectors **_MUST_** have an annotation.

_Recommendation_: Suggest closing this issue in favor of tasks to build the list of default registry functions, including information about which formatters are also selectors (see my comment in the issue for details).

_Synopsis of #375_: This is a list of tasks that remain on "markup" (open/close) support. The only open issue in this set of tasks is #262 ("Do markup elements map to registered functions?"). The fascile answer is "yes", but we are engaged in discussions of open/close syntax which might bring changes here. 

_Recommendation_: I think we should actually close both issues. Changes from our discussion of open/close can result in new, targeted issues.


## Topic: Sigils, mutability, and namespacing

## Topic: AOB?


