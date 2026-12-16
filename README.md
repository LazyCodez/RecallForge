# RecallForge

**Forge your knowledge. Remember more.**

<p align="center">
  <img src="assets/Screenshot 2026-12-16 160832.png" alt="RecallForge dashboard preview" width="100%">
</p>

RecallForge is a sleek, dark-mode flashcard platform that runs in your browser. Build revision decks, practise with spaced repetition, test yourself with quizzes, and print double-sided cards.

## Features

- Create, rename, and delete decks
- Add and edit individual flashcards
- Bulk import using `question | answer`
- Flip-card study mode with keyboard shortcuts
- Spaced repetition with Again, Hard, Good, and Easy ratings
- Review cards when they are due
- Multiple-choice quiz mode with shuffled questions and answers
- Export individual decks or back up your full library as JSON
- Import saved JSON decks and continue editing
- Print A4 flashcards, arranged for double-sided printing
- Responsive layout for desktop and mobile

## Use RecallForge

Visit **https://lazycodez.github.io/RecallForge/** once GitHub Pages has finished deploying.

Your decks are saved in your browser's local storage. They are not uploaded to a server. Use **Backup library** regularly to move your cards to another computer or browser.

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
