# UI and UX

How screens behave in every app. Looks are up to each project, in its own `DESIGN.md`; this page covers
what should feel the same everywhere: actions, forms, states, navigation, motion and accessibility.

**How to read the evidence.** Each rule carries one tag, for its core claim:

- 🟢 **Standard**: a WCAG 2.2 criterion, a law, NIST or a platform requirement.
- 🔵 **Study**: someone measured it. The limits of the study are stated.
- ⚪ **Expert**: a guideline or professional opinion. Reasonable, not proven.

Every source was opened and read on 2026-12-26. No study found covers Brazilian users of small apps
like these, so test with a few real people before trusting a detail.

## Before calling a screen done

- [ ] One primary action, labeled with a verb
- [ ] Loading, empty, error and success all exist and look different from each other
- [ ] Errors say what is wrong and how to fix it, and nothing typed is lost
- [ ] Works at 320 px wide and with text at 200%
- [ ] Works with the keyboard only, with focus always visible
- [ ] Still makes sense in grayscale
- [ ] Phone Back does what a person expects
- [ ] Every swipe or drag also has a button
- [ ] Tried on a real phone, not only in the browser's device mode

## Actions

**1. One primary button per screen; the rest are secondary or links.** ⚪
Several main calls to action weaken each other. In a list, repeated row actions use the quieter style.
[GOV.UK: Button](https://design-system.service.gov.uk/components/button/)

**2. Name the button after what it does.** ⚪
"Salvar treino", "Excluir lembrete", not "OK" or "Sim". It must make sense to someone who skipped the text above.
[NN/g: OK-Cancel](https://www.nngroup.com/articles/ok-cancel-or-cancel-ok/)

**3. Pick one button order and keep it in every dialog.** ⚪
Both orders have good arguments. Changing between them is what hurts. Same source as rule 2.

**4. Make tappable things look tappable.** 🔵
With weak visual cues, people took 22% longer to find where to click (71 people, desktop).
[NN/g: Flat UI](https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/)

**5. Keep the submit button enabled; explain what is missing after the tap.** ⚪
A disabled button does not say why. Do block the second tap while saving, and reject duplicates on the server.
[GOV.UK: Button](https://design-system.service.gov.uk/components/button/)

**6. Undo for routine actions, confirmation for serious ones.** ⚪
People dismiss frequent confirmations by reflex. When you do confirm, name the item and the consequence, and use verbs.
[NN/g: Confirmation dialogs](https://www.nngroup.com/articles/confirmation-dialog/)

**7. Keep destructive actions away from everyday ones.** ⚪
Red alone is not enough: distance and wording prevent the slip.
[NN/g: Consequential options](https://www.nngroup.com/articles/proximity-consequential-options/)

**8. Icons come with a visible text label.** ⚪
Very few icons are understood by everyone. If space forces an icon-only button, it still needs an accessible name.
[NN/g: Icon usability](https://www.nngroup.com/articles/icon-usability/)

**9. Touch targets of 48×48 px with 8 px between them; never below 24×24.** 🟢
24 px is the WCAG AA floor, with exceptions such as links inside text. 48 px is Google's recommendation. Go
larger for actions made on the move, like marking a set as done. The icon can be small; padding makes the target.
[WCAG 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) ·
[web.dev](https://web.dev/articles/accessible-tap-targets)

## Hierarchy and attention

**10. The main task goes on the first screen, with a hint that there is more below.** 🔵
57% of viewing time was above the fold and 74% in the first two screenfuls (120 people, desktop). People scroll, but attention drops.
[NN/g: Scrolling and attention](https://www.nngroup.com/articles/scrolling-and-attention/)

**11. Lead with words and position; do not count on color or size alone to be noticed.** 🔵
On phone screens, text, images and the top left drew the eye, with no significant effect of color or element size (30 people,
screenshots of Chinese apps). Color and size still show rank and state.
[Leiva et al., 2020](https://arxiv.org/pdf/2101.09176v1)

**12. Never style important content like an ad.** 🔵
A loud, isolated block may be skipped precisely because it stands out.
[NN/g: Banner blindness](https://www.nngroup.com/articles/banner-blindness-old-and-new-findings/)

**13. Group with space first, borders second.** ⚪
Less space inside a group than between groups. Blur a screenshot: groups and the main item should survive.
[NN/g: Proximity](https://www.nngroup.com/articles/gestalt-proximity/)

**14. Order and group options instead of cutting them to hit a number.** 🔵
Across 50 experiments the average effect of "too many choices" was virtually zero, with wide variation. Put the likely choice first; remove what nobody uses.
[Scheibehenne et al., 2010](https://scheibehenne.com/ScheibehenneGreifenederTodd2010.pdf)

**15. Body text of 16 px or more, in relative units, up to about 75 characters per line.** ⚪
The 16 px floor is this guide's synthesis, not a WCAG number.
[GOV.UK: Layout](https://design-system.service.gov.uk/styles/layout/)

## Forms

**16. A visible label on every field; a placeholder is not a label.** 🟢
Placeholder text disappears exactly when the person needs to check the answer.
[WCAG 3.3.2](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html) ·
[NN/g: Placeholders](https://www.nngroup.com/articles/form-design-placeholders/)

**17. Ask only for what the app will use now.** ⚪
For each field, write what is done with the answer. If nothing, delete it. What is needed later can be asked later.
[GOV.UK: Form structure](https://www.gov.uk/service-manual/design/form-structure)

**18. One column, except for parts of the same thing** (day/month/year, city/state). 🔵
Single column finished about 15 seconds faster (702 people, desktop only; conversion not measured).
[Speero](https://speero.com/post/form-field-usability-should-you-use-single-or-multi-column-forms-original-research)

**19. In longer forms, mark both required and optional fields.** 🔵
When only optional fields were marked, 32% of people hit a validation error (checkout tests; sample size not published).
[Baymard](https://baymard.com/blog/required-optional-form-fields)

**20. The right keyboard and `autocomplete` on every field.** 🟢
`inputmode="numeric"` for codes, `decimal` for weights (accept comma and point), `email`, `tel`. Avoid `type="number"` for codes.
[WCAG 1.3.5](https://www.w3.org/WAI/WCAG22/Understanding/identify-input-purpose.html) ·
[web.dev](https://web.dev/articles/sign-in-form-best-practices)

**21. Validate on submit. Add inline checks only where people often fail, after they leave the field.** ⚪
Sources disagree here: GOV.UK advises against checking on blur; Baymard and NN/g favor it. All agree on never flagging a field
while the person is still typing. Clear the error as soon as it is fixed, and always validate on the server.
[GOV.UK](https://design-system.service.gov.uk/patterns/validation/) ·
[Baymard](https://baymard.com/blog/inline-form-validation)

**22. Passwords: length only, 15+ characters when it is the only factor; no composition rules, no forced renewal.** 🟢
Check against common and leaked passwords. NIST binds US agencies; here it is the reference. If 15 is too much friction, prefer a passkey or social login over a weaker rule.
[NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)

**23. Offer "show password" and allow paste and password managers.** 🟢
Then the "confirm password" field can go (that part is ⚪).
[NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)

**24. Let people use something real before asking them to sign up.** ⚪
Does not apply to apps that are personal by nature.
[NN/g: Login walls](https://www.nngroup.com/articles/login-walls/)

## States and messages

**25. An error names the field, says what is wrong and how to fix it, in text.** 🟢
"Informe um peso maior que zero", not "Valor inválido". On a failed login, do not reveal which part was wrong.
[WCAG 3.3.1](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html) ·
[WCAG 3.3.3](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html)

**26. The error sits next to the field, and everything typed stays.** ⚪
Long forms also get a summary at the top. Only the password is cleared, after a failed login.
[GOV.UK: Error message](https://design-system.service.gov.uk/components/error-message/)

**27. Feedback follows the wait: nothing special under 1 s, an indicator from 1 to 10 s, progress beyond that.** ⚪
The tap itself always responds at once. These are rules of thumb from 1993, not precise limits.
[NN/g: Response times](https://www.nngroup.com/articles/response-times-3-important-limits/)

**28. Skeletons only for a full screen of known layout; a spinner for one part.** ⚪
Do not add one expecting it to feel faster (see Myths).
[NN/g: Skeleton screens](https://www.nngroup.com/articles/skeleton-screens/)

**29. A list is never just blank.** ⚪
Loading, empty on first use, empty because of a filter, and failed are four different states. Say why and offer the next step. If empty is the goal, celebrate it.
[NN/g: Empty states](https://www.nngroup.com/articles/empty-state-interface-design/)

**30. Confirm what was saved, and let screen readers hear it.** 🟢
Short messages go in a `role="status"` region and do not steal focus. If the result is obvious on screen, no toast is needed.
[WCAG 4.1.3](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)

**31. Update the screen before the server answers only for small, reversible actions.** ⚪
On failure, restore the old state and say so. The weakest rule here: the source documents the mechanism; when to use it is our judgment.
[React: useOptimistic](https://react.dev/reference/react/useOptimistic)

**32. Offline, keep saved content usable and say what is still to be sent.** ⚪
"Sem internet. Seu treino está salvo no celular e será enviado quando a conexão voltar."
[web.dev: Offline UX](https://web.dev/articles/offline-ux-design-guidelines)

**33. Short, common words; one idea per sentence; the main point first.** 🔵
Simpler text raised task success from 46% to 82% for people with lower literacy and from 68% to 93% for the others (50 people, one
site, in English; the rewrite also improved layout). In Brazil, 29% of people aged 15 to 64 are functionally illiterate (Inaf 2024).
[NN/g](https://www.nngroup.com/articles/writing-for-lower-literacy-users/) ·
[UNICEF/Inaf](https://www.unicef.org/brazil/comunicados-de-imprensa/analfabetismo-funcional-nao-apresenta-melhora-e-alcanca-29-por-cento-dos-brasileiros-mesmo-patamar-de-2018-aponta-novo-levantamento-do-inaf)

## Navigation on the phone

**34. Main destinations stay visible, not all behind a hamburger.** 🔵
On phones, navigation was used in 57% of cases when hidden and 86% when partly visible (179 people, phone and desktop, 2016). Fully visible navigation was not tested on phones.
[NN/g: Hamburger menus](https://www.nngroup.com/articles/hamburger-menus/)

**35. Three to five places in the bottom bar, with icon and text.** ⚪
A platform convention. Actions do not belong in it.
[Google: Navigation bar](https://github.com/material-components/material-components-android/blob/master/docs/components/BottomNavigation.md)

**36. Back closes the top layer first.** 🔵
People judge "the previous page" by what they saw, not by the URL. Warn before losing typed work.
[Baymard: Back button](https://baymard.com/blog/back-button-expectations)

**37. Every swipe, pinch or drag has a visible tap alternative.** 🟢
A kanban card also moves through a "Mover para…" menu. A keyboard shortcut alone does not count.
[WCAG 2.5.7](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html) ·
[WCAG 2.5.1](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html)

**38. One sheet or dialog at a time, with a visible Close.** ⚪
In modal ones, focus moves in, stays in, and Escape closes. Long flows get a page.
[NN/g: Bottom sheets](https://www.nngroup.com/articles/bottom-sheet/) ·
[W3C: Dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)

**39. Fixed bars respect the notch and the home indicator.** ⚪
With `viewport-fit=cover`, add `env(safe-area-inset-*)`. Check with the app installed.
[web.dev: App design](https://web.dev/learn/pwa/app-design)

## Motion and speed

**40. Animate briefly and never block input.** ⚪
About 100 ms for toggles, 200–300 ms for sheets, 400 ms at most. Nothing decorative on what is done many times a day.
[NN/g: Animation duration](https://www.nngroup.com/articles/animation-duration/)

**41. Respect `prefers-reduced-motion`.** 🟢
Motion makes some people ill. This is WCAG AAA, beyond our AA target, adopted because it is cheap.
[WCAG 2.3.3](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html)

**42. Nothing flashes more than three times a second; what moves on its own for over five seconds can be paused.** 🟢
[WCAG 2.3.1](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) ·
[WCAG 2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)

**43. Core Web Vitals in the good range for 75% of phone visits.** ⚪
LCP up to 2.5 s, INP up to 200 ms, CLS up to 0.1. Reserve space so nothing jumps under a finger.
[web.dev: Web Vitals](https://web.dev/articles/vitals)

## Accessibility: WCAG 2.2 AA

**44. Contrast of 4.5:1 for text; 3:1 for large text, controls and meaningful icons.** 🟢
In every theme and over images. It is the most common failure [WebAIM](https://webaim.org/projects/million/) detects on one million home pages.
[WCAG 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) ·
[WCAG 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)

**45. Color is never the only signal.** 🟢
"Atrasado" is red plus a word or icon; team colors come with the team name.
[WCAG 1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)

**46. Keyboard focus is always visible and never covered by a fixed bar.** 🟢
[WCAG 2.4.7](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) ·
[WCAG 2.4.11](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html)

**47. Native HTML first; everything works by keyboard and has a name.** 🟢
Actions are `<button>`, navigation is `<a>`. ARIA promises behavior that you must then build.
[WCAG 2.1.1](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) ·
[WCAG 4.1.2](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html) ·
[W3C: Read me first](https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/)

**48. Real headings, lists and landmarks.** 🟢
What looks like a heading is one.
[WCAG 1.3.1](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html)

**49. Never block zoom; fit 320 px without scrolling sideways.** 🟢
Boards and tables may scroll if each column fits.
[WCAG 1.4.10](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) ·
[WCAG 1.4.4](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html)

**50. A clean automated scan is the start, not the proof.** 🔵
On a test page with 143 planted barriers, ten tools together missed 42. Do the manual pass on every new screen.
[GOV.UK accessibility blog](https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/)

## Respecting people

Legal notes are a reading of the official texts, not legal advice.

**51. Ask for notification permission after a tap, saying what will arrive.** 🟢
iOS requires the tap; the explanation is good practice. A refusal is hard to reverse.
[WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) ·
[web.dev](https://web.dev/articles/push-notifications-permissions-ux)

**52. Group non-urgent notifications; send on time only what has a time.** 🔵
In a two-week experiment (237 people), three batches a day improved attention and mood; receiving none raised anxiety.
[Fitz et al., 2019](https://static1.squarespace.com/static/57a40c19414fb54f51f8095f/t/614a55faa7b89e25f4e48ad1/1632261627146/2019+Fitz+Batching.pdf)

**53. Leaving is as easy as joining.** 🟢
Cancel, unsubscribe and delete the account in the app, with no "contact us". Brazilian law requires this for withdrawing consent (LGPD, art. 8 §5) and for the
7-day withdrawal from online purchases (Decreto 7.962/2013, art. 5 §1). Beyond those cases it is good practice (⚪).
[LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) ·
[Decreto 7.962](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2013/decreto/d7962.htm)

**54. Optional choices start off, refusals are worded neutrally, urgency is never invented.** 🟢
Consent must be free, informed and specific. In one experiment with 1,963 US adults, aggressive tricks took sign-ups from 11% to 42%, so a high opt-in rate does not mean people wanted it.
[LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) ·
[Luguri & Strahilevitz](https://oag.ca.gov/sites/all/files/agweb/pdfs/privacy/shining-a-light-on-dark-patterns.pdf)

**55. Streaks and reminders serve the person, not the retention number.** ⚪
They can be turned off, allow rest days and never use guilt. Where children or teenagers are likely users, Brazilian law goes further: hidden stopping points, unrequested
content, rewards for time spent and excessive notifications count as encouraging compulsive use, which the provider must act to prevent (🟢).
[Decreto 12.880/2026, art. 9](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/decreto/d12880.htm) ·
[Lei 15.211/2025](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/l15211.htm)

## Myths

| Claim | What the source says |
|---|---|
| Menus should have 7±2 items | People recognize menu items, they do not memorize them. [NN/g](https://www.nngroup.com/articles/short-term-memory-and-web-usability/) |
| Design for the F-pattern | It is what happens to badly formatted text. The goal is to prevent it. [NN/g](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) |
| Everything within three clicks | Not supported by published data. [NN/g](https://www.nngroup.com/articles/3-click-rule/) |
| Red buttons convert better | One test, a few days, one site whose palette was green. Its own author warned against copying it. [HubSpot, archived](https://web.archive.org/web/2012/http://blog.hubspot.com/blog/tabid/6307/bid/20566/The-Button-Color-A-B-Test-Red-Beats-Green.aspx) |
| The thumb-zone map shows what people can reach | The researcher behind the grip studies calls it "well-known, but incorrect". People shift grip and prefer the center. [UXmatters](https://www.uxmatters.com/mt/archives/2017/03/design-for-fingers-touch-and-people-part-1.php) |
| WCAG requires 44 px targets | AA asks for 24 px. 44 is AAA. [WCAG 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) |
| Skeleton screens feel faster | In one test with 136 people on phones, the skeleton did worst, behind a blank screen. The authors ask for more testing. [Viget](https://medium.com/viget-collection/a-bone-to-pick-with-skeleton-screens-eb006536ca1c) |
| Strong passwords need a capital, a number and a symbol | NIST now forbids that rule. [NIST](https://pages.nist.gov/800-63-4/sp800-63b.html) |
| Automated tools find most accessibility problems | On one test page, the best single tool found 41%. [GOV.UK](https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/) |

## Keeping this page honest

A rule enters only with a source that was opened and supports it. When a source changes or a better study
appears, the rule changes. When our own users contradict a rule, they win, and the project records why.
