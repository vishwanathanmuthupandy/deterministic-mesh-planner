# Contributing

Thank you for your interest in contributing.

## Contribution principles

This project accepts contributions that improve:
- correctness
- traceability
- input validation
- documentation quality
- deterministic behavior
- test coverage

## Non-goals for the public version

Please do not submit contributions that:
- add customer-specific rules
- embed confidential production thresholds
- include proprietary CAD or simulation assets
- claim solver-grade accuracy without validation evidence

## Development setup

```bash
pip install -e .
python -m unittest discover -s tests -p "test_*.py"
```

## Style guidance

- keep rules explicit
- prefer clarity over compactness
- document any new engineering assumption
- add tests for every rule change

## Pull request guidance

A good pull request should include:
- problem statement
- engineering rationale
- code change
- test coverage
- any limitations or assumptions
