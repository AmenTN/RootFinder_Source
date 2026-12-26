# Root Finder Privacy Policy

**Last Updated: December 21, 2026**

This policy explains how **Root Finder** (version 0.9.5 and later, for Windows) works and what information it handles. Please read it before you install or use the program.

---

## 1. What Root Finder Is

Root Finder is a desktop helper for manually supervised username searches in the Add Friend screen of the Root app. It looks at your screen, types names into the search field, moves the mouse and clicks, and shows you which names look available.

It is an **independent program made by its developer**. It is not part of Root and is not made or endorsed by Root. You are responsible for using it only where Root's rules allow this kind of tool.

---

## 2. The Short Version

- **Everything Root Finder reads and finds stays on your computer.** Screen reading and text recognition (OCR) run locally. Pictures of your screen are never uploaded.
- Root Finder connects to the internet in **three situations only**: the license check, a bug report (only if you press Send), and a connection check. They are described in section 5.
- There are **no ads, no analytics, and no tracking**, and your information is **not sold**.

---

## 3. What Root Finder Can Access on Your Computer

- **Your screen.** To find the Friends icon and read the search results, it takes screenshots of the screen or of a selected area. Text recognition is done on your computer with the Tesseract engine that comes inside the installer.
- **Your mouse and keyboard.** It moves the pointer, clicks, and types the names it is checking. It listens for only two keyboard shortcuts, **F9 (Stop)** and **F10 (Pause)**. It does not record anything else you type.
- **Your clipboard.** It copies text only when you press a Copy button.

Because it can take full-screen screenshots, anything visible on your screen at that moment can appear in them. Close private windows before a search.

---

## 4. Files Stored on Your Computer

Root Finder keeps its files in its install folder (normally `%LOCALAPPDATA%\RootFinder`). Nothing in this list is sent to the developer.

| What | Details |
|---|---|
| Settings | Language, theme, and search options |
| Logs | The names checked and the result for each. You can export or clear them from the Logs page. |
| `screens` folder | The **last 12 screenshots**, used to see where the program clicked. They may show other content on your screen. |
| `error.log` | Technical details if the program crashes |
| `license` folder | Your license files (section 5.1) and `gate.log`, a short note about license problems |

**To remove them:** clear the Logs from the program, delete the `screens` folder, or uninstall Root Finder. The uninstaller can keep or remove your data when you choose.

---

## 5. Internet Connections

### 5.1 License check

Root Finder needs a license. When it starts, and while you activate it, it contacts the developer's **license service** (hosted on Cloudflare).

- **Sent from your computer:** a device identifier and the name of the tool. The identifier is a one-way value made from a random secret stored in the `license` folder and the Windows machine ID. It cannot be turned back into your machine ID, and the service stores only a hash (SHA-256) of it.
- **Received:** a digitally signed license that only works on your computer and expires on the day your license ends.
- **When you activate with the `/cb link` command in your Root community,** the CreditBot bot sends your Root user ID and the activation code to the same service, so it can link your license to this computer. CreditBot's own privacy policy describes that part.
- The license service keeps: your Root user ID, the tool, the date the license ends, purchase records, and the device hash. Like any web service, Cloudflare processes the IP address of each request.
- A license works on **one computer at a time**. Activating another computer stops the first one. Without internet, the program works for up to 24 hours after the last successful check.

### 5.2 Bug report (only when you press Send)

The **Report a bug** window sends something only after you write a message of 10 to 1,500 characters and press **Send**. The report contains:

- The message you wrote, and the optional contact you typed
- The app version, your Windows version, language, theme, and the page, status, and format you were using

It does **not** include screenshots, logs, or files. The report goes through the developer's relay (also hosted on Cloudflare) to the developer's **Telegram** bot, so Telegram receives it too. **Do not put passwords or private information in the message.**

### 5.3 Connection check

To pause a search when your connection is bad, Root Finder measures your connection by opening short connections to `1.1.1.1`, `8.8.8.8`, and `www.google.com` (port 443). It sends no personal data in these checks, but those services can see your IP address, as with any connection.

**Nothing else.** Root Finder does not upload your screenshots, search logs, settings, or the names you check.

---

## 6. How the Developer Uses Information

The developer uses the license records and bug reports only to run licenses, give support, fix problems, and prevent abuse such as sharing one license between many computers. Information is **not sold** and is **not shared** with anyone except the services that carry it (Cloudflare for the license service and relay, and Telegram for bug reports).

---

## 7. Retention

- **On your computer:** until you delete it or uninstall.
- **License service:** until the license has ended and the developer deletes the record, or until you ask for deletion (section 9).
- **Bug reports:** kept in the developer's Telegram chat for as long as needed to understand and fix the problem.

---

## 8. Security

- Connections use HTTPS.
- Licenses are digitally signed, so they cannot be edited or created by users.
- Root Finder does not collect passwords, payment details, or government ID.
- The program does not need administrator rights.

No software can be guaranteed to be completely secure.

---

## 9. Your Choices

- You can use Root Finder without ever sending a bug report.
- You can delete the program's files on your computer at any time (section 4).
- You can ask the developer to **delete** the information held by the license service, or to tell you what it holds. Use the contact in section 12 and include your Root user ID. After deletion, your license stops working.

---

## 10. Children's Privacy

Root Finder is not directed toward children. Use it only if you meet the minimum age required by Root.

---

## 11. Changes to This Policy

We may update this policy when Root Finder changes. The **Last Updated** date at the top will change when we do.

---

## 12. Contact

**Root Finder**
Developer contact: [add your Root community link or username here]
