Projects in this repository

Investment Operations Dashboard: a task and SOP tracker for investment operations, with an optional local AI that drafts SOPs. Details below.

Engagement Letter Generator: turns a tax practice's billing sheet into a branded, ready-to-sign engagement letter. Details at the bottom.

Contained in this repository are two different versions of my Investment Operations Dashboard.

Investment_Ops_Dashboard_Sanitized is all human input. It's a very small file that's easy to run and change to fit your needs. Just download it and run it, and it will pop up in your browser.

Investment_Ops_Dashboard_Ai.html is the same dashboard with AI SOP generation, so it can draft your SOPs for you. It takes some setup, and it's Windows only.

Everything in both versions is sample data and stays on your computer. Don't enter client names, account numbers, or anything confidential.

Running the dashboard with AI SOP generation

You'll need Python installed, since the setup scripts are written in it. Then download these four files into one folder:

Investment_Ops_Dashboard_Ai.html
Start SOP Writer.bat
install_llama.py
start_qwen.py

You'll also need a copy of Qwen from Hugging Face (huggingface.co). Download the GGUF version in Q4_K_M and put the .gguf file in the same folder. Pick a size that fits your computer, since the model has to fit in your RAM or graphics memory.

Qwen is the AI model. To run it you need llama.cpp, a small program that loads the model and serves it from your PC. You don't have to hunt it down. Open PowerShell in your folder and run:

python install_llama.py

That downloads llama.cpp into the folder and picks the right version for your hardware, NVIDIA CUDA or Vulkan. If it picks wrong or fails, run python install_llama.py --backend vulkan, which works on NVIDIA, AMD, and Intel graphics.

Then double-click Start SOP Writer.bat. It starts Qwen and opens the dashboard. Keep the black window open while you work, and close it when you're done so your memory is freed up.

Open an SOP on any task, wait for the AI panel to say it's connected, add some notes, and click Draft SOP, and you should be good to go.

How it works

Starting the .bat runs llama.cpp as a server on your own PC at 127.0.0.1:8080, an address that only your computer can reach. The dashboard talks to that server, so your notes and the drafts never leave your machine.

Good to know

Always read what the AI writes. A small local model can get details wrong, and anything it wasn't told shows up as [CONFIRM: ...] for you to fill in. The more detail you give it, the better the draft.

If it won't start, run python start_qwen.py --info in PowerShell. It shows your hardware, the model it found, and whether it should fit.

Engagement Letter Generator

This one started as a plain PDF: a static price sheet for tax preparation services. Every new client meant reading the sheet, adding up returns, schedules, K-1s and rush fees by hand, then typing a letter around the total. I turned that into Engagement_Letter_Generator.html, a single file that builds the whole engagement letter for you while you fill in the bill.

What it does

Pick the client's returns and the price starts at your list price, which you can raise for a harder return. Enter how many extra schedules or K-1s they need and it prices each one.

Enter the date the client's information came in and the due date, and it works out the rush fee on its own from two tiers you set. You can also override it by hand.

Add extra meeting hours at your hourly rate, and any unpaid balance from last year. The letter shows the current year subtotal, the prior balance, and the total due, and adds a callout saying the balance and prepayment are due before work starts if you turn that policy on.

The letter writes itself as you type: scope of services, client responsibilities, an itemized fee table, rush fee explanation, payment terms, and signature lines for your team member and the client. Anything still missing is highlighted so it doesn't go out half finished.

Click Export letter to PDF and choose Save as PDF. The file is named after the client and tax year automatically, and the control panel is left off the printout.

Make it yours

The Firm settings tab holds your firm name and address, your logo, your brand colors, your return types and prices, per-item charges, rush tiers, included meeting time, hourly rate, payment methods and policies. The prices that ship with it are samples, so replace them with your own. You can export your settings to a file as a backup or to share with the rest of the team, and import them on another computer.

Private by design

It's one HTML file with no installs, no server and no internet connection. A strict content security policy blocks it from loading or sending anything, so client details never leave the browser. Firm settings are saved in that browser only, client information isn't saved at all, and anything imported is checked and cleaned before it's used. It also works in dark mode and on smaller screens.

To use it, download Engagement_Letter_Generator.html and open it in your browser.
