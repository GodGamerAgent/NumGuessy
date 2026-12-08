# NumGuessy

A lightweight, single-file **Guess the Number** web game built with HTML, CSS, and vanilla JavaScript.

## Features

- **Three Difficulty Levels**
  - **Easy:** 1–50 (10 attempts)
  - **Medium:** 1–100 (10 attempts)
  - **Hard:** 1–500 (12 attempts)
- **Proximity Hints:** Displays *Very close!* (within 5), *Getting warm.* (within 15), or *Cold.* after each wrong guess.
- **Game Tracking:** Tracks attempts used, attempts remaining, previous guesses, and your best score across rounds.
- **Input Validation & Keyboard Support:** Ignores empty or out-of-range inputs without consuming an attempt, and supports pressing `Enter` to submit guesses.

## Getting Started

No build tools or dependencies are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/NumGuessy.git
   cd NumGuessy
   ```
2. Open `index.html` directly in any web browser.

## Project Structure

```text
NumGuessy/
├── index.html   # Complete game markup, styles, and logic
├── README.md    # Project documentation
├── LICENSE      # MIT License
└── .gitignore   # Ignored OS and editor files
```

## License

This project is licensed under the [MIT License](LICENSE).
