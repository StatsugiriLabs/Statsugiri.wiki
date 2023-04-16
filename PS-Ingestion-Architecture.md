## Architecture
![PsIngestionDesign](https://user-images.githubusercontent.com/35093968/232256612-7d28b23d-3d53-4431-a7e6-72c0efb728e6.png)

For further technical details, please reference this [blog post](https://kelvinkoon.dev/posts/state-machines-pipelines-pokemon/).

The PS Ingestion pipeline retrieves and stores teams daily from Pokémon Showdown. The teams are stored in DynamoDB to be used by other services, such as the `PsTeamsService`. Due to Twitter API [policy changes](https://twitter.com/TwitterDev/status/1621026986784337922), [@OrderUpTeamsBot](https://twitter.com/OrderUpTeamsBot) and the `PsTeamTwitterWriterLambda` have been deprecated.

To perform PS team ingestion, the pipeline is comprised of extraction, transform, and write states. The extraction state retrieves the users and replays for the requested format. The transform state parses replays for the user teams. The write state stores the information into storage. The pipeline is orchestrated through AWS Step Functions and scheduled through an EventBridge cron job. S3 buckets are used as intermediary stores to bypass the Step Functions 256 KB payload limit.

Please see the StatsugiriInfra Wiki to deploy the `PsIngestionStack`.