# Multi-Laptop Test Report (Release Candidate)

**Owner:** Member C | **Installer under test:** `DesktopAIAssistant-Setup.exe` (from Member A) | **Version / commit:** not recorded | **Test date:** 2026-11-12

Goal: prove that the installed app works on computers that are **not** the developers' laptops, especially one **without Python**.

---

## 1. Laptops

| ID | Owner | Windows version (`Win+R` > `winver`) | Edition (Home / Pro) | 64-bit? | Python installed? | Antivirus | Screen scaling (100/125/150%) | Monitors |
|---|---|---|---|---|---|---|---|---|
| L1 | Member C (Developer Laptop) | Windows 10 (22H2) | Pro | Yes | Yes | Not recorded | Not recorded | Not recorded |
| L2 | External Test Laptop 1 | Windows 10 (22H2) | Pro | Yes | No | Not recorded | Not recorded | Not recorded |
| L3 | External Test Laptop 2 | Windows 11 | Not recorded | Yes | Yes | Not recorded | Not recorded | Not recorded |

**Status:** The installer was tested on all three laptops. Every performed applicable test passed without application errors; the only untested area was Ollama (S23). See the results table and the record gaps noted below.

---

## 2. Preparation (before testing)

Historical preparation notes for this test round:

- A `v1.0.0-rc1` pre-release installer was prepared so testers could download it exactly like a real user (GitHub > Releases). The exact installer version/commit used on each laptop was not recorded above.
- Each tester uses their **own Gemini API key** (https://aistudio.google.com/apikey). Never share keys in the group chat.
- Keep a screen recorder or `Win+Shift+S` ready for screenshots of problems.
- A **log file** (for example `%LOCALAPPDATA%\DesktopAIAssistant\logs\app.log`) was requested to help diagnose errors on other laptops; it is not implemented in the current code, so diagnosis still depends on screenshots and error text.

---

## 3. Test steps (run on every laptop)

Mark **Pass / Fail / N/A** in the results table (section 4). Write the Issue number for every Fail.

| Step | Test | Expected result |
|---|---|---|
| S1 | Download the installer from the GitHub release page | Download completes |
| S2 | Run it. If Windows shows **"Windows protected your PC"**: click **More info > Run anyway** (the app is not code-signed) | Setup wizard opens |
| S3 | Finish the installation | Installs without error; Start menu shortcut exists |
| S4 | Start the app | Bubble or tray icon appears within a few seconds; no console window; no crash |
| S5 | First-run API key flow: paste the key in Settings, save | Key accepted; no key shown in plain text afterwards |
| S6 | Ask a short question | Answer streams in word by word; window does not freeze |
| S7 | Press the hotkey in **Notepad** | Assistant opens |
| S8 | Press the hotkey in **Edge/Chrome** | Assistant opens |
| S9 | Press the hotkey in **VS Code** (if installed) | Assistant opens |
| S10 | Select text in a browser, press the hotkey ("Explain this") | Assistant explains the selected text |
| S11 | Select nothing, press the hotkey | Assistant just opens, no error |
| S12 | Click **Explain screen** | Answer describes the screen; assistant window is not in the screenshot |
| S13 | Ask 2 questions, close the app completely (tray > Quit), start it again | Old chats are in History |
| S14 | Tray icon menu: Open AI Assistant, Settings, Exit | All work; Exit really ends the app (check Task Manager) |
| S15 | Switch theme (dark/light) and restart | Theme is remembered |
| S16 | Turn **Wi-Fi off**, ask something | Friendly "no internet" message; no freeze or crash |
| S17 | Wrong API key, ask something | Friendly "invalid key" message; then correct key works again |
| S18 | Enable **Start with Windows**, **restart the laptop**, log in | App starts by itself (Task Manager > Startup shows the entry) |
| S19 | Disable it, restart, log in | App does not start |
| S20 | If a second monitor or 125%/150% scaling is available | Windows stay on screen, text is not cut off |
| S21 | Check resource use (Task Manager > Details) while idle | Reasonable (write the RAM number in the notes) |
| S22 | **Uninstall:** Settings > Apps > Installed apps > Desktop AI Assistant > Uninstall | App removed; no entry left in Task Manager > Startup; shortcut gone |
| S23 | (Only on a laptop with Ollama) Wi-Fi off, switch to Ollama, ask something | Local model answers |

---

## 4. Results

Legend:
- PASS = Test completed successfully
- FAIL = Test failed
- N/A = Not applicable
- PENDING = Not tested yet

| Step | L1 | L2 | L3 | Issue # |
|---|---|---|---|---|
| S1 | PASS | PASS | PASS | - |
| S2 | PASS | PASS | PASS | - |
| S3 | PASS | PASS | PASS | - |
| S4 | PASS | PASS | PASS | - |
| S5 | PASS | PASS | PASS | - |
| S6 | PASS | PASS | PASS | - |
| S7 | PASS | PASS | PASS | - |
| S8 | PASS | PASS | PASS | - |
| S9 | PASS | PASS | PASS | - |
| S10 | PASS | PASS | PASS | - |
| S11 | PASS | PASS | PASS | - |
| S12 | PASS | PASS | PASS | - |
| S13 | PASS | PASS | PASS | - |
| S14 | PASS | PASS | PASS | - |
| S15 | PASS | PASS | PASS | - |
| S16 | PASS | PASS | PASS | - |
| S17 | PASS | PASS | PASS | - |
| S18 | PASS | PASS | PASS | - |
| S19 | PASS | PASS | PASS | - |
| S20 | PASS | PASS | PASS | - |
| S21 | PASS | PASS | PASS | - |
| S22 | PASS | PASS | PASS | - |
| S23 | N/A | N/A | PENDING | - |

**L1 Summary:**
- Application tested successfully on the developer laptop.
- All performed applicable tests passed.
- No application errors encountered.
- No release-blocking issue reported so far.

**L2 Summary:**
- Tested successfully on Windows 10 Pro (22H2).
- Python was not installed on this laptop.
- Installer successfully installed and launched the application.
- All performed applicable tests passed.
- No application errors encountered.

**L3 Summary:**
- Tested successfully on Windows 11.
- Python was installed on this laptop.
- Installer successfully installed and launched the application.
- All performed applicable tests passed.
- No application errors encountered.

**Overall Summary:**
- Application tested successfully on three different laptops.
- One laptop without Python also passed the applicable tests.
- No application errors encountered.
- Ollama functionality was not tested on any laptop (S23: N/A on L1/L2, pending on L3).

**Record gaps to confirm:** the L1 summary previously said the GitHub Release download test (S1) was still pending, while the results table records S1 as PASS on all three laptops. One of the two is wrong; the tester should confirm which. The exact installer version/commit, antivirus, display scaling, monitor count, idle RAM, and install time were not recorded.

---

## 5. Notes per laptop

### L1: Developer Laptop (Member C)

- Windows version: Windows 10 Pro 22H2
- Python installed: Yes
- Source code available: Yes
- Installer tested: Yes
- Application status: PASS
- Windows warnings during installation: None reported
- Time from double-click to a usable app: Not recorded
- RAM used when idle: Not recorded
- Problems found: No application errors encountered during performed tests
- Screenshots: To be added if needed
- Overall result: PASS for performed applicable tests

### L2: Windows 10 Pro Laptop

- Windows version: Windows 10 Pro 22H2
- Python installed: No
- Source code available: Not recorded
- Installer tested: Yes
- Application status: PASS
- Windows warnings during installation: Not recorded
- Time from double-click to a usable app: Not recorded
- RAM used when idle: Not recorded
- Problems found: No application errors encountered
- Screenshots: Not required
- Overall result: PASS for performed applicable tests

### L3: Windows 11 Laptop

- Windows version: Windows 11
- Python installed: Yes
- Source code available: Yes
- Installer tested: Yes
- Application status: PASS
- Windows warnings during installation: Not recorded
- Time from double-click to a usable app: Not recorded
- RAM used when idle: Not recorded
- Problems found: No application errors encountered
- Screenshots: Not required
- Overall result: PASS for performed applicable tests

---

## 6. Bugs found

No bugs were recorded during this test round.

| Issue | Laptop | Step | Severity (High / Medium / Low) | Assigned to | Fixed in | Retested |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

For every bug open a GitHub Issue (**Bug report** template) with: steps, expected, actual, Windows version, laptop ID, the log file and a screenshot. Label `bug`, add `ui` / `ai` / `system`, and assign the owner.

---

## 7. Sign-off

Release can go ahead when:

- [ ] All **High** bugs are fixed and retested on the laptop where they appeared — no bugs were recorded in this round
- [x] At least one laptop **without Python** passed S1 to S6, S18 and S22 — L2 passed all of these
- [ ] Remaining Medium / Low bugs are written in the README under "Known limitations" — known limitations are documented there; no Medium/Low bugs were recorded here
- [ ] The installer used for the final test is the same file that goes to the GitHub Release — not recorded; confirm the exact installer version/commit before a final release

Tested by: Rana Ali Hassnain
Date: 2026-11-12