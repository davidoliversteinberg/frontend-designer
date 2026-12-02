# Designing for phones

Start with the moment of use. Who opened this page, from where, what do they need to see before acting, and what counts as finished? A notification may bring a reviewer directly to one revision. A marketer opening a campaign may need to scan several deadlines. Use customer evidence or the brief to choose the priority. Treat an inferred priority as a hypothesis.

## Choose how the page changes

- **Reflow** when the task and reading order already work in one column. A short brief can keep its headings, paragraphs and edit action. Let titles wrap at the user's text size.
- **Change the composition** when desktop panes depend on simultaneous space. A filtered task queue can lead to a full-width detail view. Back restores filters, position and focus. A direct link opens the named object. Resizing preserves selection and unfinished edits. Choose the transition where real content stops fitting.
- **Design a dedicated task view** when the entry point, sequence or evidence differs materially. An approval notification can open the exact asset revision with a route to the wider task. Use the same object, permissions, workflow rules and saved state across presentations. A separate URL makes sense when the task is worth linking to independently.

## Navigation around the task

Check the current integration branch for a shared compact header before adding navigation to a page. Extend its existing destinations and slots so the product presents one header. Start with the whole phone screenshot. Identify what tells the person where they are, what returns them to their work, and which destinations they switch between frequently. A focused review can use a compact context header, a direct return to its queue and a labeled menu for the broader workspace. A few peer destinations used throughout the day can justify a persistent bottom bar. Preserve access to global tools and use the host product’s shared navigation patterns.

When workspace navigation has several destination groups, consider a full-screen view. Keep the current workspace and a reachable close control at the top. Let destinations scroll and return focus and task context on dismissal. Verify the whole panel at a short phone height in addition to portrait. Smaller sets of local actions may fit in a popover.

Check the top bar, side rail, page navigation and floating tools together at entry and mid-scroll. Open navigation by touch, identify the current destination, visit another destination and return to the same filtered item. Check the narrowest supported width and the point where the desktop shell first crowds the content. Inspect the outer edges for clipped account controls and watch whether overlays cover the final row or Save. A passing inner form can coexist with a failing shell. Identify the owning component and report the limitation when a shared fix is outside the brief.

Apple calls out the space a sidebar consumes. Android adapts primary navigation to the available window. Use both as precedents when choosing an Axiom composition. [Apple sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars) and [Android adaptive navigation](https://developer.android.com/develop/ui/compose/layouts/adaptive/build-adaptive-navigation)

## CMP example: an asset needs a decision

Lead with the asset title, revision and reason for review. Give the creative the available width and preserve its aspect ratio. Put the relevant comment or checklist beside the evidence in reading order. Keep required checks and blocking issues visible before approval. Let people open supporting history, inspect the asset at useful scale and return to the decision. Use the workflow's own labels for approval and requesting changes.

Use one leading edge for title, preview and feedback. Keep the version near the title and leave a larger gap before the next decision. Use Axiom body type for the reviewer's comment; allow it to wrap. Where two versions must be compared, keep versions explicitly labeled and preserve the same crop and zoom when switching. A persistent action area earns its space only if the preview, last comment and text input remain usable.

## Verify the phone task

Open the real entry point at a representative phone width. Identify the object and version, inspect the required evidence, act, and return. Exercise the longest realistic label, enlarged text, touch-only access and the on-screen keyboard when typing matters. Check Back and a transition between compact and wide layouts with an item selected. Record the route, state and screenshots. Distinguish browser emulation from checks on a physical phone.

### Mobile navigation round trip

When a task changes mobile navigation or depends on a compact shell, use touch at the reported width (or a representative phone width) and follow the actual entry point through these steps in the same browser session:

1. Open the local sections and the workspace menu, each separately. Close each using its visible close control. Check that the same route, active item, and in-progress state are still available. Verify focus returns to a usable trigger and reopen it without refreshing.
2. Use the in-product Back or parent-list destination. Check that the landing page still uses its compact navigation and that its controls fit and respond to touch. Reopen the item from the list and exercise the original action again. Test browser Back separately when it is part of the flow.
3. If instance, workspace, or product switching exists, open the picker and select a different available option. Assert the visible context and expected destination or data change. Test reload only when persistence is intended. Verify separate pickers independently when they serve different purposes.
4. Recheck the most constrained relevant width and both sides of the affected layout breakpoint. Save a screenshot after a return step as well as the open menu. Report the routes, observed state, and browser or device.

In Brand Health, start at Stride Health. Open and close the sections picker and workspace menu. Tap **Brands**, verify the compact Brands list, reopen Stride, and switch to **Stride Sandbox** in the workspace menu. Verify the selected demo instance after reload. Exercise **Product** separately and confirm the destination. Use the same principle in other products with their own parent routes and context switches.

## Design precedents

- Apple groups related content through alignment, space and disclosure. Apply that relationship with Axiom text roles and spacing tokens. [Apple layout guidance](https://developer.apple.com/design/human-interface-guidelines/layout)
- Google's list-detail pattern keeps the selected object across one-pane and two-pane layouts. [Google adaptive layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts)
- Airbnb brings guest contact actions into the reservation a host is handling. Use the entry context to decide which action deserves proximity. [Airbnb reservations](https://www.airbnb.com/resources/hosting-homes/a/reservations-redesigned-765)
- CMP documents asset preview, versioning and compliance review. Use the actual workflow to decide which evidence must survive a compact layout. [CMP content workspace](https://docs.optimizely.com/content-marketing-platform/docs/content-workspace) and [CMP compliance review](https://docs.optimizely.com/content-marketing-platform/docs/compliance-checker-overview)
