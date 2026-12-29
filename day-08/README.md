# Day 8: XSS and output escaping

What I built: A Python script (day-08/xss.py) that simulates a malicious comment containing an XSS script tag, compares unsafe raw HTML output against output escaped with Python's html.escape() function, and prints a recommended Content-Security-Policy (CSP) header.

What it printed: The unsafe HTML preserved the live script tag (Browser runs a script in the unsafe page: True), while the safe HTML converted <, >, and " into HTML entities (<, >, ") so the script tag was neutralized (False). It also output the extra defense header: Content-Security-Policy: default-src 'self'.

What I learned: How XSS turns untrusted user input into executable code inside other visitors' browsers, how output escaping converts special HTML characters into harmless display text, and why combining escaping with a Content-Security-Policy header provides an extra layer of protection.

![output](output_day8.png)

> How: open Day 8 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day8.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- XSS: a script typed into a comment runs in other people's browsers
- Escape on output: < becomes &lt;
- Content-Security-Policy is an extra shield

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-08` (it is fine if it is already there).
3. Make the file `day-08/xss.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-08/xss.py`. Colab: start a new cell with the line `%%writefile day-08/xss.py`, paste the script under it and run the cell.
4. Run it from the repo folder: `python day-08/xss.py`. Colab: `!python day-08/xss.py`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day8.png`.
6. Open the practice app, post the script comment on /comments and see what happens (your laptop only).
7. Finish `day-08/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day8.png` and add the line `![output](output_day8.png)`.
8. Save it on GitHub: `git add .` then `git commit -m "Day 8: XSS and output escaping"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
9. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-08 and check your files are there. Copy that address, paste it in the Day 8 box below and press Send. Day 9 opens at once.
10. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Show a comment that runs a script in unsafe HTML, then escape it so it shows as plain text.

## Run
```
python day-08/xss.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
