# Bowling scorecard

## Purpose

Define the scorecard's expected turn progression and scoring for open frames
and spares in the Lane Five bowling example.

## Requirements

### Requirement: Record a gutter game

The game SHALL accept zero pins for every roll, advance after each player's two-roll frame, and show a cumulative score of zero for every player after ten frames.

#### Scenario: Five players bowl gutter games

- **WHEN** each player records zero pins on both rolls in every frame
- **THEN** the active player advances in order after each frame
- **AND** all five final scores are zero

### Requirement: Score one pin per roll

The game SHALL total the fallen pins from an open frame without awarding a spare or strike bonus.

#### Scenario: Five players knock down one pin on every roll

- **WHEN** each player records one pin on both rolls in all ten frames
- **THEN** all five final scores are twenty

### Requirement: Score a spare with five pins per roll

The game SHALL recognize ten pins across two rolls as a spare, use the next roll for the spare bonus, and allow the tenth-frame bonus roll.

#### Scenario: Five players knock down five pins per roll

- **WHEN** each player records five pins on both rolls in each of the first nine frames and records the tenth-frame spare bonus roll
- **THEN** every frame scores fifteen points
- **AND** all five final scores are 150
