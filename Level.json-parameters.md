An example of a dungeon is as follows
```
    {
      "name": "Bass Dungeon",
      "theme": "Jungle",
      "boss_name": "The Bass Boss",
      "themed_drill_levels": [
        {
          "tags": ["bass"],
          "count": 6
        }
      ],
      "goal_speed_percent": 0.8,
      "card_review_number": 8,
      "boss_card_review_number": 4,
      "boss_level_arenas": 3,
      "complete_drill_levels": 0
    },
```

# Dungeon parameters
| Parameter     | Meaning |
|----------|-----|
| name| Name of the dungeon|
| theme| Theme for the dungeon (Medeval, Jungle, Antarctic, Lava or Machine) |
| boss_name| Name of the boss|
| boss_level_arenas| # of enemy arenas in boss level|
|card_review_number| Number of times we want to review each flashcard from the deck in a level |
|boss_card_review_number| How many times we want to review each flashcard from the deck in a bossfight |
