# RecallForge

**Forge your knowledge. Remember more.**

<p align="center">
  <img src="assets/Screenshot 2026-12-16 160832.png" alt="RecallForge dashboard preview" width="100%">
</p>

RecallForge is a sleek, dark-mode flashcard platform that runs in your browser. Build revision decks, practise with spaced repetition, test yourself with quizzes, and print double-sided cards.

## Features

### Dashboard and progress
- At-a-glance stats for total flashcards, cards due, cards reviewed, and learning progress
- Weekly study activity chart showing your review sessions
- Current study streak based on the days you review
- "Up next" panel that highlights the deck with cards ready to review
- Search and filter decks by deck name or subject
- See the next scheduled review date for each deck and individual card

### Create and organise
- Create, rename, and delete decks
- Give each deck a subject and choose an emoji
- Add and edit individual flashcards
- Bulk import using `question | answer`

### Study and test yourself
- Flip-card study mode with keyboard shortcuts
- Spaced repetition with Again, Hard, Good, and Easy ratings
- Adaptive review intervals that adjust to each card's ratings
- See session accuracy and how many cards you remembered or need to revisit
- Review cards when they are due
- Multiple-choice quiz mode with your own custom wrong-answer options
- Shuffled questions and answer choices

### Export and print
- Export individual decks or back up your full library as JSON
- Import saved JSON decks and continue editing
- Save a one-step safety copy before importing JSON decks, with an option to restore it
- Print A4 flashcards, arranged for double-sided printing
- Responsive layout for desktop and mobile

## Use RecallForge

Visit **https://lazycodez.github.io/RecallForge/** once GitHub Pages has finished deploying.

Your decks are saved in your browser's local storage. They are not uploaded to a server. Use **Backup library** regularly to move your cards to another computer or browser. Before importing JSON decks, RecallForge saves the current library in this browser as a one-step restore point. Select **Restore pre-import backup** to swap back; each new JSON import replaces that restore point.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open the **Actions** tab and allow the deployment workflow to finish.
4. Visit https://lazycodez.github.io/RecallForge/.

## Bulk import format

One flashcard per line:

```text
What does CPU stand for? | Central Processing Unit
What is RAM? | Random Access Memory
```

## Printing

Open a deck and select **Print cards**. In the print dialog, enable double-sided printing and choose **Flip on long edge**. Cut along the dashed borders.

## Privacy

Decks are saved locally in your browser. Clearing browser data can remove them, so export a backup before clearing site data.

---

Made with RecallForge.
