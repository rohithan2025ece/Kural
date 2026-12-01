# Kural (குரல்): a voice wage ledger for daily-wage workers

Built for the Build for Bharat challenge, Round 2.

## The problem
Daily-wage workers (construction labourers, painters, domestic workers) are often paid in pieces and usually have no record of their own of the days they worked or the money still owed. The contractor's notebook is the only written account, so in a dispute the worker has only memory.

## What this prototype does
One core flow, end to end, entirely by speaking:

1. The worker taps the big mic button and says an entry, for example: *"Inniku Suresh maistri kitta oru naal velai pathen, 200 rupai koduthaaru"* (worked a full day with Suresh maistri, got 200 rupees).
2. Kural picks out the contractor, full or half day, and the amount paid. If something is missing it asks one short question.
3. For a new contractor it asks the agreed daily wage once.
4. It reads the entry back and saves it only after the worker says yes.
5. The worker can ask how much a contractor still owes and hear the total (days worked × daily wage − amount paid).

The whole interface and the spoken prompts switch between **Tamil, Hindi and English**.

## When voice does not work
- If nothing is heard, Kural asks again slowly. After two failures a **type-or-tap panel** opens, so a noisy site or a speech problem does not block the worker.
- A **tap entry form** needs no voice at all, for workers who are deaf or speech-impaired, and a "helper is recording" option lets a family member or co-worker record on someone's behalf.

## How to run it
It is a single file with no build step and no API keys.
Open `index.html` in **Google Chrome** (best speech support) over https, for example via GitHub Pages, and allow the microphone.

## How it works
- Plain HTML, CSS and JavaScript in one file.
- Speech recognition and spoken replies use the browser's built-in Web Speech API.
- Entries are stored only in the browser's local storage. There is no server, login or payment.

## Honest limits
- This prototype **simulates the phone call in a browser**. The product described in the idea is a phone line that also works on basic keypad phones; that needs a telephony service and reliable Indian-language speech recognition, which are not part of this prototype.
- Browser speech recognition quality varies by language, accent and noise, and has only been tried informally.
- Number and name understanding covers common cases only (digits and a few number words in Tamil, Hindi and English).
- The record is one-sided and **not legal proof**. It is meant to help a worker keep his own account.
