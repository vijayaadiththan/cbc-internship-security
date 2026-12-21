# Day 3: How the web talks: HTTP

What I built: A Python script (`day-03/headers.py`) that uses Flask's built-in test client to send a local GET request to the practice app (`practice-app/app.py`), prints the HTTP status and response headers, and flags which of the five core security headers are missing.

What it printed: Status 200 OK, the default response headers (such as Content-Type and Content-Length), and the list of missing security headers found (`Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`, and `Referrer-Policy` — update this list if your output showed fewer).

What I learned: How to inspect HTTP response headers offline without starting a server or browser, how to run the same check on a live site I own with `curl -I`, and what each missing header protects against:
- Content-Security-Policy (CSP): Blocks unauthorized scripts and resources to help prevent Cross-Site Scripting (XSS) and data injection.
- X-Frame-Options: Stops other sites from embedding the page in an iframe to defend against clickjacking.
- X-Content-Type-Options: Set to `nosniff` to prevent browsers from guessing file types (MIME-confusion attacks).
- Strict-Transport-Security (HSTS): Forces HTTPS connections to protect against protocol downgrade and man-in-the-middle attacks.
- Referrer-Policy: Limits how much URL data is shared in the `Referer` header to reduce information leakage.

![output](output_day3.png)

> How: open Day 3 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day3.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- A request goes in, a response with a status code comes back
- Headers like Content-Security-Policy and X-Frame-Options protect a site
- curl -I shows only the headers

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-03` (it is fine if it is already there).
3. Make the file `day-03/headers.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-03/headers.py`. Colab: start a new cell with the line `%%writefile day-03/headers.py`, paste the script under it and run the cell.
4. `pip install flask` (the practice app uses it).
5. Run it from the repo folder: `python day-03/headers.py`. Colab: `!python day-03/headers.py`.
6. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day3.png`.
7. When you run it, it reads the headers of practice-app/app.py.
8. Write in README what each missing header protects against.
9. Finish `day-03/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day3.png` and add the line `![output](output_day3.png)`.
10. Save it on GitHub: `git add .` then `git commit -m "Day 3: How the web talks: HTTP"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
11. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-03 and check your files are there. Copy that address, paste it in the Day 3 box below and press Send. Day 4 opens at once.
12. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Read the HTTP response headers of the practice app and list the missing security headers.

## Run
```
python day-03/headers.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
