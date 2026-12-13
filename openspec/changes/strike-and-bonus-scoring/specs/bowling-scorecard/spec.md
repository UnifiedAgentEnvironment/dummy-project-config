## ADDED Requirements

### Requirement: Score strikes

The game SHALL recognize a strike when the first roll of a frame knocks down all ten pins and SHALL award the next two rolls as bonus pins before finalizing that frame's cumulative score.

#### Scenario: A strike is followed by two ordinary rolls

- **WHEN** a player rolls ten pins, then three pins, then four pins
- **THEN** the strike frame scores seventeen points

### Requirement: Grant tenth-frame strike bonuses

The game SHALL allow two bonus rolls after a strike in the tenth frame and one bonus roll after a spare in the tenth frame.

#### Scenario: Tenth-frame strike receives two bonus rolls

- **WHEN** a player rolls a strike in the tenth frame and records two bonus rolls
- **THEN** the game ends after the second bonus roll and includes both in the tenth-frame score
