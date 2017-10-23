Gets json data for miki leaderboards
## Routes
### /api/1/leaderboards/exp
Get global leaderboards for experience.

Required query tags
```
[required] key - api key
[optional] amount  (default: 25, max: 100) - amount of records to pull in one time.
[optional] offset (default: 0 , max: N/A) - offset of records
```