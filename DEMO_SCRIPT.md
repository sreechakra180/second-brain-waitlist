# Demo script: Second Brain Waiting List

Video: [DEMO_VIDEO.mp4](./DEMO_VIDEO.mp4) (48 s, Live Web)

| Time | On screen | Narration |
|---|---|---|
| 0:00-0:09 | Title card | Before building a product, ask who wants it. This single page collects sign-ups for the Second Brain project. |
| 0:09-0:17 | Architecture diagram | The form saves each sign-up in the browser, and the list can be exported to Excel. |
| 0:17-0:23 | Join the list | I join with a sample address, and the page confirms it. |
| 0:23-0:37 | A counter to fix before launch | One warning. The number of people on the list starts at an invented value and grows by itself. That would mislead visitors, so replace it with the real count before publishing. |
| 0:37-0:47 | How to run and status | To collect sign-ups from other people, it needs a server or a form service. Right now, each list stays in one browser. |

<!-- detailed-video:start -->
## Detailed video

Video: [DEMO_VIDEO_DETAILED.mp4](./DEMO_VIDEO_DETAILED.mp4) (3:07, 1080p)

| Time | On screen | Narration |
|---|---|---|
| 0:00 | Thirty people joined. None of them exist | The counter on this page starts at thirty before anyone signs up. I found that in the code, and it has to go. |
| 0:07 | The problem, on the live page | Before you build a product, you want to know if anyone wants it. A waiting list is a cheap way to find out. |
| 0:14 | The problem, on the live page | This page is one HTML file. It needs no server, and no account. |
| 0:20 | The problem, on the live page | I join with a sample address, and the page says thank you. |
| 0:25 | The hidden admin panel | The owner presses control, shift and A, and a small admin panel appears. |
| 0:30 | The hidden admin panel | From here, the list can be saved as an Excel file, or cleared. |
| 0:35 | What it can do | These are the main features. Email sign-up form. Saved in the browser. |
| 0:41 | What it can do | Also: export to Excel. No server needed. |
| 0:46 | Architecture | The whole design fits in one picture. The form saves each address in the browser's own storage. |
| 0:52 | Architecture | The counter and the Excel export read from the same place. |
| 0:57 | One run, step by step | Here is one run, step by step. Enter an email. Save it in the browser. |
| 1:03 | One run, step by step | Then: update the counter. Export the list to Excel. |
| 1:08 | Saving a sign-up | First it checks for the same address, so nobody joins twice. |
| 1:13 | Saving a sign-up | Then it adds the time and saves the list. The email format is checked by the browser itself. |
| 1:19 | The Excel export | The export uses a library called SheetJS. It turns the list into a sheet, and the browser downloads it. |
| 1:27 | The Excel export | The date is part of the file name, so older exports are not replaced. |
| 1:32 | The counter is invented | Now the most important finding. The number on the page starts at thirty, before anyone has joined. |
| 1:39 | The counter is invented | And on each of the next four days, it can grow by about a hundred on its own. |
| 1:44 | What visitors see | The page shows the invented number plus the real one, and says and counting. Visitors would believe it. |
| 1:51 | Design choices | Why is it built this way? One file is easy to host anywhere. |
| 1:56 | Size and tools | It is built with HTML, CSS, JavaScript and SheetJS. |
| 2:02 | Size and tools | In total, it has about 322 lines of code in 4 files. There are no automated tests yet. |
| 2:10 | Why this must change | Please do not publish it like this. A false number misleads people, and in many countries it is not allowed. |
| 2:17 | Why this must change | The fix is small: delete the invented part, and show the length of the real list. |
| 2:23 | What a reviewer should know | The second problem is bigger than it looks. Each visitor's address stays in that visitor's own browser. |
| 2:30 | What a reviewer should know | So the admin panel shows only the people who joined on this same computer. |
| 2:34 | What a reviewer should know | There are no tests. For a page this small, a short manual checklist would do. |
| 2:40 | How to make it real | A form service, or one small server route, would collect the addresses in one place. |
| 2:46 | How to make it real | Then add a consent line, because an email address is personal data. |
| 2:51 | Run it yourself | To run it yourself, there is one command. You find it in the README. |
| 2:56 | Run it yourself | Its status today: completed, live tested locally. |
| 3:01 | Closing card | With an honest counter and a real place for the data, this page is ready to use. |

<!-- detailed-video:end -->
