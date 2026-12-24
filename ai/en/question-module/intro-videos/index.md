---
layout: question-manual
---

# Intro videos

An **intro video** is a video shown to the candidate on the **introduction screen** of a test, before the first question: a welcome message, the instructions of the exam, a presentation of the tools the candidate is about to use.

Intro videos are managed in **two steps**:

1. You **upload** the video in this module, once.
2. You **select** it in each test that must show it — the same video can be used by several tests.

A video has **one language**, and it is only offered in the tests of that language.

Open the page through the menu **Intro videos**. The menu is shown to the **main administrator** of the account.

![Intro videos page](img/01-liste-videos.png)

The table lists the videos with their **ID**, **description** and **language**. **Export to Excel**, in the action bar, downloads the list.


## Add a video {#add-a-video}

Adding a video is done in **two steps**: declare the language, then describe the video and upload the file.

### Step 1 — Declaration

1. From the **Intro videos** page, click **Add a video** in the action bar.

    ![Video creation dialog](img/02-modal-creation.png)

2. Choose the **language** of the video, among the languages of your account.
3. Click **Save**. The platform creates the record and opens it.

> ⚠️ **The language is locked** — It cannot be changed once the record is created. If you picked the wrong language, delete the video and create it again.

### Step 2 — Description and file

![Record of a video without a file](img/03-fiche-video.png)

**Details** card:

- **Language** — read-only (set at creation).
- **Description** — the name under which the video is offered in the tests. Choose a label that tells the videos apart: *"Welcome — 2027 entrance exam"* rather than *"Video 1"*. Click **Save** to record it.
- When the video is used, the line **"This video is used in the following tests:"** lists the tests concerned.

**Video file** card:

- **Drag and drop** the file into the zone, or **click** the zone to pick it on your computer. The upload starts at once and its progress is displayed.
- Once the file is uploaded, a **player** appears at the top of the page so you can check the video, and a **Delete the video** button appears under the zone.

![Record of a video once the file is uploaded](img/04-video-deposee.png)


## File format {#file-format}

| Property | Expected |
|---|---|
| Container | **MP4** (`.mp4`) — the only format accepted |
| Video | **H.264** |
| Audio | **AAC** |

A file with another extension is refused with the message "Only MP4 files are accepted."; so is a file renamed to `.mp4` that is not an MP4.

> 💡 **Size and length** — The file is sent directly to the storage service, without a strict size limit, but the candidate has to load it before the test: keep the video short (one to three minutes) and compress it (720p is enough for a talking-head or a screen recording).

> 💡 **Video in other formats** — Export it to MP4 H.264 / AAC from your editing tool. It is the format every browser plays, including the secure browser used for proctored tests.


## Replace or remove the file {#replace-or-remove-the-file}

- **Replace** — drop a new file on the zone: it takes the place of the previous one, in every test that uses the video.
- **Remove** — click **Delete the video**. The file is removed **at once, without confirmation**; the record is kept, and the video is no longer offered in the tests until a new file is uploaded.

> ⚠️ **Video used by tests** — Removing the file of a video selected in a test leaves that test without a video to play. Replace the file rather than removing it.


## Associate a video with a test {#associate-with-a-test}

1. Open the test from the menu **Tests** (see **[Tests](/ai/en/question-module/test-forms/)**).
2. Go to the **Initial and Final Screens** tab.
3. In **Introduction video**, select the video. The list offers the videos **in the language of the test** that **have a file**; **No video introduction** removes the video from the test.

    ![Initial and Final Screens tab of a test with an introduction video](img/05-test-video-introduction.png)

4. The **eye** button next to the list (**Watch the video**) plays the selected video in a window, to check your choice.

    ![Preview of the introduction video from the test](img/06-apercu-video.png)

5. Click **Save**.

> 💡 **A video does not appear in the list?** — Check that its language is the language of the test, and that its file has been uploaded.


## What the candidate sees {#what-the-candidate-sees}

When a test has an introduction video, its introduction screen is titled **"Please watch this video that contains important information about your test"** and displays the video, with its playback controls, above the **intro screen text** of the test. The candidate plays the video, then starts the test with the button of the page.

The video is **not mandatory**: a candidate who starts the test before the end of the video sees the window **"The video has not ended"**, which reminds them that the video holds important information and offers **Watch video** or to start the test anyway.

Use **Save & Try test**, in the header of the test, to see the introduction screen as a candidate.


## Filters {#filters}

The **Filters** panel offers:

- **Search** — free text on the description.
- **Language** — the language of the videos. The list opens on the videos in English: select another language, or **All languages**.

The **Description** column can be sorted.


## Delete a video {#delete-a-video}

1. On the row of the video, click the **Delete** icon.
2. Confirm on the page that opens. The record and its file are deleted.

> ⚠️ **Video used by tests** — Deletion is **refused** with the message "This video cannot be deleted because it is used in the following tests:" followed by their names. Select another video (or **No video introduction**) in those tests first, then retry.


## Best practices {#best-practices}

- **One video per language**: a video is only offered in the tests of its language. For a test available in French and in English, upload one video for each.
- **Describe the content, not the file**: the description is what you will read in the list of a test, months later.
- **Keep it short**: the candidate watches the video just before a timed test. Say what is specific to this test; general instructions belong in the intro screen text.
- **Do not put anything in the video that changes often** (dates, room numbers): replacing the file affects every test that uses the video.
- **Check the result as a candidate** with **Save & Try test** after associating the video.
