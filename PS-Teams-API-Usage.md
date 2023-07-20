The Statsugiri PS Teams API is provided for free for other developers to easily develop on top of it. It can be reached at `https://api.statsugiri.gg/` as the endpoint.

## Shortcuts
- [`GET /team/{team_id}`](https://github.com/Statsugiri/Statsugiri/wiki/PS-Teams-API-Usage#get-teamteam_id)
- [`GET /teams/{format}/{date}`](https://github.com/Statsugiri/Statsugiri/wiki/PS-Teams-API-Usage#get-teamsformatdate)
- [`GET /teams/{format}/today`](https://github.com/Statsugiri/Statsugiri/wiki/PS-Teams-API-Usage#get-teamsformattoday)
- [Query Parameters](https://github.com/StatsugiriLabs/Statsugiri/wiki/PS-Teams-API-Usage#query-parameters)

## `GET /team/{team_id}`
```bash
curl https://api.statsugiri.gg/team/8fd79d4b-7767-4597-b59d-8fdc927f4bae

# 200 OK
# > {
# >   "format_id": "gen9vgc2023regulationc",
# >   "snapshot_date": "2023-04-14",
# >   "team": {
# >      "team_id": "79615bb4-e343-4610-a4a7-2e9bd13f4a9a",
# >      "pkmn_team": [
# >         "chi-yu",
# >         "chien-pao",
# >         "dondozo",
# >         "dragonite",
# >         "flutter mane",
# >         "ting-lu"
# >      ],
# >      "rating": "1668",
# >      "replay_id": "gen9vgc2023regulationc-1827278409",
# >      "replay_upload_date": "2023-03-22"
# >   }
# > }
```

## `GET /teams/{format}/today`
`today` represents the UTC date 2 hours ahead to provide buffer for the data pipeline scheduling.
```bash
curl https://api.statsugiri.gg/teams/gen9vgc2023regulationc/today

# 200 OK
# > {
# >   "num_teams": 100,
# >   "format_id": "gen9vgc2023regulationc",
# >   "snapshot_date": <CURRENT_DATE_UTC>
# >   "teams": [...]
# > }
```

## `GET /teams/{format}/{date}`
```bash
curl https://api.statsugiri.gg/teams/gen9vgc2023regulationc/2023-04-14

# 200 OK
# > {
# >   "num_teams": 100,
# >   "format_id": "gen9vgc2023regulationc",
# >   "snapshot_date": "2023-04-14",
# >   "teams": [
# >      {
# >         "team_id": "8fd79d4b-7767-4597-b59d-8fdc927f4bae",
# >         "pkmn_team": [
# >            "annihilape",
# >            "blissey",
# >            "farigiraf",
# >            "iron hands",
# >            "staraptor",
# >            "sylveon"
# >         ],
# >         "rating": "1839",
# >         "replay_id": "gen9vgc2023regulationc-1834309372",
# >         "replay_upload_date": "2023-04-01"
# >      },
# >      [...]
# >      {
# >         "team_id": "cd27d3b4-ff3b-4abe-a7d9-8704d7eafbef",
# >         "pkmn_team": [
# >            "chi-yu",
# >            "chien-pao",
# >            "dragonite",
# >            "flutter mane",
# >            "lilligant",
# >            "torkoal"
# >         ],
# >         "rating": "1627",
# >         "replay_id": "gen9vgc2023regulationc-1839413972",
# >         "replay_upload_date": "2023-04-08"
# >      }
# >   ]
# > }
```

### Query Parameters

#### Filtering by Pokémon
Filter for Pokémon with `pkmn` query parameters. Filter by up to 6 Pokémon (ie. `?pkmn=arcanine&pkmn2=amoonguss&pkmn3=palafin`).
```bash
curl https://api.statsugiri.gg/teams/gen9vgc2023regulationc/today?pkmn=amoonguss

# 200 OK
# > {
# >   "num_teams": 26,
# >   "format_id": "gen9vgc2023regulationc",
# >   "snapshot_date": <CURRENT_DATE_UTC>
# >   "teams": [...] # teams featuring Amoonguss
# > }
