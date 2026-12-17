# Methodology and Validation

## Decision This Demo Supports

Reconcile what was billed against what the model says should have been billed.

## Walkthrough

Open a flagged service or client and separate timing, top-up or credit from a possible missing charge.

Check the summary against an underlying row or detailed panel before interpreting it. For a scenario control, change one assumption at a time so the effect is traceable.

## Data and Limits

The website describes this as an illustrative demo. This release packages the already served browser implementation and its sample fixtures, not an internal workbook, native build, or production dataset. A mismatch is an exception to investigate, not proof of leakage.

## Technical Notes

Start a local static server as shown in the README. The entry point is index.html, with no back-end service in this release. The site may request Google Fonts; it does not include the portfolio analytics script or collect portfolio GA events. Browser storage, where used by the demo, is local to the browser.
