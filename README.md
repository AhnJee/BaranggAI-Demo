# Ingat BarangAI

Ingat BarangAI is an interactive demo of a barangay typhoon dashboard for people who cannot receive or act on a warning alone, such as seniors, persons with disability, and people without a phone. It walks a barangay officer through one typhoon: checking the official weather bulletin, seeing who should be reached first and why, sending alerts to responders and residents, reading their replies, and tracking each person until they are safe, with rescue teams assigned where needed.

## Team

- Prince Gian B. Alicudo
- Krystal Emerald A. Pedro

University of the Cordilleras

## How to open the demo

1. Download this repository: click **Code**, then **Download ZIP**, and unzip it.
2. Double-click `index.html`. It opens in your web browser.

There is nothing to install. An internet connection is only needed to load the fonts.

To try it, press **START TYPHOON RESPONSE**, then follow the five steps. The big button at the bottom of each step takes you to the next one.

**Blank version:** add `?blank` to the end of the page address to start without the story. The list of people and the bulletin are empty, and you type in the responders' replies yourself. Use made-up names only. Nothing is sent or saved, and a refresh clears everything.

## How the demo works

Everything is in one file, `index.html`. The design includes three AI jobs, and an officer checks each result before it is used:

| AI job | Main function | What it does in the demo | Who decides |
|---|---|---|---|
| 1. Read the bulletin | `readBulletin()` | Finds the signal number, area, rainfall, hazards and landfall time using simple pattern matching. If several signals are listed, it takes the one for Baguio or Benguet. "Leave home by" is set to two hours before landfall. | The officer marks every field ✓ Correct or ✗ Wrong. |
| 2. Rank who goes first | `score()` and `queue()` | Calculates a fixed formula: priority = hazard × need × difficulty − support, with need +1 if the person has no phone. | The officer reviews the order and can move someone up with a reason, or undo the move. |
| 3. Sort the replies | `sortReply()` | Looks for Tagalog, Ilocano and English words, and sorts each reply into safe, evacuated, needs rescue or unclear. Urgent words are checked first, and replies like "not safe" or "nobody answered" stay unclear so the officer reads them. | The officer decides on every reply. |

**What is simulated**

- **The AI:** no AI model runs in this demo. Pattern matching stands in for jobs 1 and 3, and job 2 is a plain calculation.
- **Messages:** no SMS is sent and no calls are made. The replies are written into the page and arrive at random after 1 to 10 seconds. If the bulletin or a person's details change after the alerts go out, the page shows the new version of each affected message, and the officer approves it before it counts as sent.
- **Time and weather:** "Demo: skip 30 minutes" stands in for waiting, and the weather at the top is fixed.
- **Rescue teams:** choosing a team shows the SMS it would get. Each SMS asks for one thing at a time: OTW (on the way), then DITO (arrived), then SHELTER (brought to the shelter) or WALA (nobody home). A team sent to check on someone can also reply LIGTAS (safe at home). When the officer confirms a reply, the next question is sent; if the officer has not confirmed yet, "Demo: skip 30 minutes" shows it being sent automatically. The replies are made up and arrive after 3 to 7 seconds. Each team does one rescue at a time, and a team that is no longer needed is told not to go. In the story, nobody is home when a team reaches Jun Castillo, so he is marked "Not found" until the officer learns where he is. There is no live tracking.

The Ilocano and Tagalog messages are drafts for native speakers to check.

## Note: all data is fictional

All people, places, bulletins, and replies in this demo are made up. It does not send real messages or use live weather data, and simple pattern matching stands in for the AI. Do not use it for real emergencies.
