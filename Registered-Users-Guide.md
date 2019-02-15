# Registered Users Guide

If you are a **Registered User**, you have special powers!  Namely: marking questions for deletion; adding new questions; and submitting edits for approval.

All of these commands can be used in `#trivia`, as well as via private message with **ainu**.  However, make sure you specify the `#trivia` channel name immediately after the command if you're doing the latter.

## Editing Questions with Substitution

This method uses RegEx (Regular Expressions) to replace text.  It is CaSe SeNsItIvE, and special characters need to be escaped with a `\`, e.g. `\(` or `\)`.

### Examples

**RegEx Substitution with Special Characters:**
```
<ainu>  32489: ART Renoir depicted this mythical character having to choose the most beautiful of 3 goddesses?
<ainu> Time's up! The answer was Paris ("The Judgment of Paris").
<cars> !report 32489 s/Paris \("The Judgment of Paris"\)/Paris
<ainu> cars: Regex substitution detected: Question edited!
```

## Editing Entire Questions

This method defaults to the **question number** and not the round number, so use `!showround <round number>` to make sure you have the right number.

## Marking Questions for Deletion

## Reporting Questions