Gets json data for miki leaderboards

## Types
Leaderboards User
```
id     : long
name   : string
avatar : string
score  : int
```

## Routes
### /api/1/leaderboards/exp
Get global leaderboards for experience.

Parameters
```
<required> key - api key
[optional] amount  (default: 25, max: 100) - amount of records to pull in one time.
[optional] offset (default: 0 , max: N/A) - offset of records
```

### /api/1/leaderboards/exp/:id
Get local leaderboards for experience.

Parameters
```
<required> key - api key
[optional] amount  (default: 25, max: 100) - amount of records to pull in one time.
[optional] offset (default: 0 , max: N/A) - offset of records
```