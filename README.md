# GrantGuard

GrantGuard is a GenLayer intelligent contract for reviewing grant and milestone deliveries against natural-language requirements.

## What it does

GrantGuard takes:
- a proof URL
- milestone rules
- a short delivery note

It then:
- fetches the proof page using live web data
- evaluates the delivery against the provided milestone rules
- returns:
  - approved or rejected
  - score from 0 to 10
  - short reason

## Why this fits GenLayer

This project is a GenLayer-native milestone verification use case.

It combines:
- live web data
- AI evaluation
- validator consensus

This makes it suitable for checking whether a grant or milestone delivery appears real, relevant, and aligned with the expected work.

## Contract methods

### Write method
- `check_milestone()`

### View method
- `get_check_data()`

## Example test used

Proof URL:
`https://github.com/labiletosky/bountyjudge`

Milestone rules:
`Milestone must show a real shipped build, clear implementation evidence, and visible relevance to the requested work.`

Delivery note:
`Submission includes the contract repo and explains the delivered milestone clearly.`

## Example result

- approved: true
- score: 8
- reason: The repo shows a real contract build with clear milestone relevance.

## Files

- `grantGuard.py` — main GenLayer contract
- `README.md` — project overview