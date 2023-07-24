## PsTeamIngestion Pipeline SOP

### Ingestion Data Clean-up and Backfill 
A backfill may be required if the ingestion pipeline did not run for a specific day or poor quality data is ingested (eg. due to timeouts from Pokémon Showdown).
1. If data must be cleaned up, please use the script found in `src/scripts/ddb_manip/delete_ingestion_snapshot.py`. Follow the prompts to delete data given a format, date, and stage.
2. To backfill a specific snapshot date, go into the AWS console and access [Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html). Start a new execution of the `PsIngestionStateMachine` with the following input.
```
{
  "format": "gen9vgc2023regulationd",
  "snapshot_date": "2023-01-01"
}
```