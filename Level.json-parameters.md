# Basic Example for level.json
```
{
  "starting_answer_speed_sec": 5,
  "goal_answer_speed_sec": 0.38,
  "midgame_start_speed_percent": 0.1,
  "midgame_goal_speed_percent": 0.7,
  "name": "Treble and Base",

  "dungeons": [
    {
      "name": "The Treble Dungeon",
      "theme": "Dungeon",
      "boss_name": "Treble Trouble",
      "themed_drill_levels": [
        {
          "tags": ["treble"],
          "count": 6
        }
      ],
      "goal_speed_percent": 0.8,
      "card_review_number": 8,
      "boss_card_review_number": 4,
      "complete_drill_levels": 0
    },
    {
      "name": "Bass Dungeon",
      "theme": "Jungle",
      ...
    }
  ]
}
```

# Dungeon parameters
| Parameter     | Meaning |
|----------|-----|
| name| Name of the dungeon|
| theme| Theme for the dungeon (Medeval, Jungle, Antarctic, Lava or Machine) |
| boss_name| Name of the boss|
| boss_level_arenas| # of enemy arenas in boss level|
|enemy_card_count| How many cards should enemies drill the player on? |
|card_count_multiplier| Number of times we want to review each flashcard from the deck in a level |
|boss_card_count_multiplier| How many times we want to review each flashcard from the deck in a bossfight |
|themed_drill_levels| How many levels at the beginning should focus only on specific cards|
|complete_drill_levels|How many levels at the end should focus on all cards?|
