I want to be clear: **I am not ignoring bugs.**

Every project has bugs. Even big ones like Windows, macOS, and Google have bugs. The difference is what the developer does about them.

**My promise:**
- I read every bug report
- I fix bugs as soon as I can
- I write down every fix on this page
- I don't hide problems

If you find a bug — thank you. You are helping make FilmsAdd better.

---

## How I handle bugs

1. **Report** — someone finds a bug and tells me (GitHub Issues)
2. **Check** — I try to reproduce it myself
3. **Fix** — I find the cause and fix it in the code
4. **Test** — I check that the fix works
5. **Release** — I publish a new version
6. **Document** — I write it down here

---

## Fixed bugs

### ✅ Bug #1 — Placeholders not translating (v1.2)

**Problem:**
When switching language to EN, the placeholders stayed in Russian.

**Cause:**
The `setLang()` function forgot to update placeholders.

**Fix:**
Added `phTitle` and `phDesc` to translations and updated them in `setLang()`.

**Status:** Fixed in 1.2 Pre-Release

---

## Known bugs (being fixed)

### ⏳ Bug #2 — Movies are not saved

**Problem:**
Refreshing the page loses all movies.

**Why:**
FilmsAdd uses temporary browser links. They die when you refresh.
