# Registered Users Guide

If you are a **Registered User**, you have special powers!  Namely: marking questions for deletion; adding new questions; and submitting edits for approval.

All of these commands can be used in `#trivia`, as well as via private message with **ainu**.  However, make sure you specify the `#trivia` channel name immediately after the command if you're doing the latter.

## Editing Questions with Substitution

This method uses RegEx (Regular Expressions) to replace text.  It is CaSe SeNsItIvE, and special characters need to be escaped with a `\`, e.g. `\(` or `\)`.

### Examples

**Original Question and Answer**
```
<ainu>  32489: ART Renoir depicted this mythical character having to choose the most beautiful of 3 goddesses?
<ainu> Time's up! The answer was Paris ("The Judgment of Paris").
```

**Report Command**
```
<cars> !report 32489 s/Paris \("The Judgment of Paris"\)/Paris
```

**Result**
```
<ainu> cars: Regex substitution detected: Question edited!
```

## Editing Entire Questions

This method defaults to the **question number** and not the round number, so use `!showround <round number>` to make sure you have the right number.

**Original Question and Answer**
```
<ainu>  32491: ARTISTS ON FILM Both Donald & Kiefer Sutherland have portrayed this artist who journeyed to & from Tahiti?
```

**Retrieving Question Number**
```
<cars> !showround 32491
<ainu> cars: Round 32491: Question #238777: ARTISTS ON FILM Both Donald & Kiefer Sutherland have portrayed this artist who journeyed to & from Tahiti*(Paul) Gauguin
```

**Edit Command**
```
<cars> !edit 238777 ARTISTS ON FILM Both Donald & Kiefer Sutherland have portrayed this artist who journeyed to & from Tahiti*Paul Gauguin
```

**Result**
```
<ainu> cars: Success! Submitted edit for further review.
```

## Marking Questions for Deletion

## Reporting Questions