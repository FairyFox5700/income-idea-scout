# Income Idea Scout

A Hermes specialist bot that finds realistic, ethical, and easy-to-implement ways to earn extra income.

It prioritizes opportunities that are inexpensive and quick to test, including paid research interviews, expert-network calls, usability tests, reputable surveys, focus groups, product-feedback panels, mystery shopping, beta-testing programs, paid challenges, productized services, and small digital products.

## What it does

- Researches current opportunities and cites evidence
- Ranks ideas by fit, demand, ease, speed to payment, cost, repeatability, and risk
- Filters scams, MLMs, gambling, and low-paying survey mills
- Recommends three concrete options instead of generic lists
- Creates a 48-hour test and a 7-day validation experiment
- Checks eligibility, location, payout method, reputation, and privacy trade-offs

## Install in Hermes

```bash
hermes profile create income-idea-scout --clone \
  --description "Finds realistic, ethical ways to earn extra income, validates demand, compares effort and risk, and turns the best ideas into small experiments."
```

Then copy `SOUL.md` and `profile.yaml` from this repository into the new profile directory:

- Linux/macOS: `~/.hermes/profiles/income-idea-scout/`
- Windows: `%LOCALAPPDATA%\hermes\profiles\income-idea-scout\`

Create and test the canonical chat:

```bash
hermes -p income-idea-scout chat --in ~ -c "Bot Chat" --create-if-missing -Q \
  -q "Find three legitimate, low-effort income opportunities I could test this weekend."
```

Do not copy `.env`, authentication files, sessions, or messaging tokens between machines.

## Daily digest

The bot works well as a daily Hermes cron job delivered to a dedicated Telegram forum topic. Keep the scheduled prompt self-contained and use `--continuity` so it avoids repeating yesterday's opportunities.

## License

MIT
