Gets json data for miki leaderboards
## Routes
### /api/1/leaderboards/exp
Get global leaderboards for experience.

Required query tags
```
key - api key
```

Optional query tags
```
amount  (default: 25, max: 100) - amount of records to pull in one time.
offset (default: 0 , max: N/A) - offset of records
```