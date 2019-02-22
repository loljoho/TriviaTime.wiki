**NOTE:** whenever you can, please use the `!delete` or RegEx replace form of `!report` instead of the regular `!report`, which takes longer to approve!

# Registered Users Guide

If you are a **Registered User**, you have special powers!  Namely: marking questions for deletion; adding new questions; and submitting edits for approval.

All of these commands can be used in `#trivia`, as well as via private message with **ainu**.  However, make sure you specify the `#trivia` channel name immediately after the command if you're doing the latter.

### User Login

By default, your hostmask should be registered with your username, and you won't need to login.  If you have problems however, use the following command with your username and password:
```
/msg ainu !user identify <username> <password>
```
With the `username` and `password` with which you should have been provided.

---

## Editing Questions with Substitution

This method uses RegEx (Regular Expressions) to replace text.  It is CaSe SeNsItIvE, and special characters need to be escaped with a `\`, e.g. `\(` or `\)`.

### Command
```
!report <round number> s/<original text>/<new text>
```

### Example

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

---

## Editing Entire Questions

This method defaults to the **question number** and not the round number, so use `!showround <round number>` to make sure you have the right number.

### Command
```
!edit <question number> <new question text>*<new answer text>
```

### Example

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

---

## Marking Questions for Deletion

This method simply flags a question for deletion.  You should supply the round number, as well as a short and succinct description as to why it should be deleted.

### Command
```
!delete <round number> <reason>
```

### Examples
```
!delete 3827 seen where???
!delete 90210 politically incorrect
```

---

## Reporting Questions

This method simply flags a question for review.  Try to edit questions with substitution or edits, but if you're unsure, go ahead and use this command.

**NOTE: Please use this method as sparingly as possible, as it's the most difficult method with which to deal.  Try to use `!report` with substitution, `!delete`, or `!edit` whenever possible!**

### Command
```
!report <round number> <reason>
```

### Examples
```
!report 18476 outdated
```