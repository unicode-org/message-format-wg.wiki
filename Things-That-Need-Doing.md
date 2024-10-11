This page is to keep track of all of the items that are needed in order to ship MF2.0 v46.1

## Address all `Preview-Feedback` and TechPreview issues

- [ ] Close all [preview-feedback issues](https://github.com/unicode-org/message-format-wg/issues?q=is%3Aissue+is%3Aopen+label%3APreview-Feedback)
- [ ] How to perform non-integer exact number selection [#675](https://github.com/unicode-org/message-format-wg/issues/675), [#842](https://github.com/unicode-org/message-format-wg/pull/842), [#859](https://github.com/unicode-org/message-format-wg/pull/859)
- [ ] Whether omitting the `*` variant key should be permitted [#603](https://github.com/unicode-org/message-format-wg/issues/603)

## Function Interaction and Resolved Values

- [x] How best to define value resolution [#678](https://github.com/unicode-org/message-format-wg/issues/678)
- [?] Specify the handling of "resolved values"
- [x] Specify the interaction of declarations, selectors, and variable references. [#824](https://github.com/unicode-org/message-format-wg/pull/824)
- [ ] Create tests

## Error handling

- [x] Ensure that a complete enumeration and error types is in place
- [x] Fix requirements for error handling [#782](https://github.com/unicode-org/message-format-wg/issues/782) (ECH)
- [x] Ensure that error requirements are defined in the specification (EAO)
- [x] Ensure that error fallback format is define for each error state (EAO)
- [x] Update tests to match

## Bidi and whitespace handling

- [x] Whether to relax constraints on complex message start [#610](https://github.com/unicode-org/message-format-wg/issues/610)
- [x] Finish design of bidi isolation support in the message syntax [#746](https://github.com/unicode-org/message-format-wg/issues/746) (APP) 
- [x] Address the handling of pattern-exterior whitespace (PEWS) with regard to UAX31 (APP)
- [ ] Write tests (See [#902](https://github.com/unicode-org/message-format-wg/pull/902) and [#904](https://github.com/unicode-org/message-format-wg/pull/904)) (TIM)

## Interchange Data Model

_This is no longer a required deliverable. It is an informative annex. As a result, none of the following are required to exit Tech Preview._

- [ ] Specify the **Interchange Data Model**
   - [ ] Are namespaces separated from the name or all-one-field? (blocking)
- [ ] Ensure that there are implementations
- [ ] Update tests
- [ ] A specification for a one-to-one mapping between the data model and XLIFF 


## Function Sets

- [X] Specify or drop the **Registry Data Model** [#815](https://github.com/unicode-org/message-format-wg/pull/815) _dropped_
- [ ] Establish function set maintenance procedures [#634](https://github.com/unicode-org/message-format-wg/pull/634)
   - [x] Design doc done
- [ ] Add resolved value and composition sections to existing functions
- [ ] Rename/refactor registry.md to reflect function set name and design for function sets
- [ ] Categorize all functions and all options. Functions may be `[Standard]` or `[Optional]`. Options may be `[Standard]` or `[Optional]`.
- [ ] Update tests

## Markup

- [x] Whether markup should support additional spaces [#650](https://github.com/unicode-org/message-format-wg/issues/650)

## Expression Attributes

- [x] Whether "attribute-like" behavior is needed and what form it should take [#642](https://github.com/unicode-org/message-format-wg/issues/642)

## Tests

- [x] Create complete tests for syntax (TIM) [#843](https://github.com/unicode-org/message-format-wg/issues/843)
- [ ] Create complete tests for formatting
- [ ] Create complete tests for selection
- [ ] Create complete tests for each `[Standard]` function set function.

## Informative Annexes

This includes:
- [x] format to parts (EAO) (on 2024-06-24 the WG discussed not including this)
- [ ] interchange data model (see above)
- [ ] explainer (to be used by CLDR-TC, ICU-TC, TAG, TG5)


## Publication

- [ ] Review and approve the details of the stability policy as a WG

## Later?

- [ ] Develop a user guide (perhaps by extending [messageformat.dev](https://messageformat.dev/docs/quick-start/) - PRs can be submitted [here](https://github.com/lucacasonato/messageformat.dev/).)

## Chair Resources

Nudge the CLA server:
* http://cla-assistant.io/check/unicode-org/message-format-wg?pullRequest=###