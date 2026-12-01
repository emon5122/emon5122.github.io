---
title: "\"1.2\" should be \"এক দশমিক দুই\": fixing numbers in Bangla text-to-speech"
date: "2026-12-01"
video: "cFVHtKEgEpc"
summary: "My Bangla voice read numbers as nonsense. The fix was not a better model but a small, tested function that writes numbers out the way people say them."
---

My Bangla voice assistant read "1.2" as nonsense. The voice itself was fine; the problem was the text going into it. Speech engines are trained on words, and a digit string with a dot in it is not a word.

**Why it matters.** Real speech is full of numbers: prices, percentages, times, dates and phone numbers. A voice that stumbles on every one of them is not usable, however good it sounds otherwise.

**The fix.** Before any Bangla text reaches the voice, my speech gateway runs it through a small number normaliser. It is one pure function with no dependencies and its own tests, and it writes numbers out the way people say them:

| Written | Spoken |
|---|---|
| 1.2 | এক দশমিক দুই |
| 3.14 | তিন দশমিক এক চার |
| 12% | বারো শতাংশ |
| 1,500 or ১৫০০ | এক হাজার পাঁচশো |
| 2,50,000 | দুই লাখ পঞ্চাশ হাজার |
| 10:30 | দশটা ত্রিশ |
| 7:00 | সাতটা |
| 2026-12-16 | ষোলো ডিসেম্বর দুই হাজার ছাব্বিশ |
| ৳500, Tk 500, 500 BDT | পাঁচশো টাকা |

**The rules behind it.**
- Decimals: the whole part as a number, then each digit after the point on its own.
- Big numbers use the Indian grouping people actually say: হাজার, লাখ, কোটি.
- Times read like a clock, and ISO dates get a month name.
- Anything that looks like a phone number or a code (a leading zero, or ten digits or more) is read one digit at a time.
- Bangla digits and ASCII digits both work, and text with no numbers passes through untouched.

**Takeaways.**
1. When speech sounds wrong, look at the input text before you blame the model.
2. Normalise in one place, in front of every voice, so each engine gets the same clean text.
3. Keep it a pure function with a table of tests: every new mistake becomes one more test line.
