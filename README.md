# Bunny blue-green deploy

A composite GitHub Action that deploys a directory to [Bunny](https://bunny.net) Storage with a blue-green switch.

The pull zone's linked storage zone is the live one, so it is the only deploy state. The action:

1. syncs the directory to the other (idle) storage zone — uploads changed and new files (compared by SHA-256), then deletes stale ones;
2. points the pull zone at it and reads the pull zone back to verify the switch;
3. purges the pull zone cache.

A failed sync never touches live traffic. Rolling back is pointing the pull zone at the other zone.

## Usage

```yaml
- uses: actions/download-artifact@v7
  with:
    name: dist
    path: dist/

- uses: bogolyandras/bunny-blue-green-deploy@v1
  with:
    api-key: ${{ secrets.BUNNY_API_KEY }}
    pull-zone-id: ${{ secrets.BUNNY_PULL_ZONE_ID }}
    storage-zone-a: ${{ secrets.BUNNY_STORAGE_ZONE_A }}
    storage-zone-b: ${{ secrets.BUNNY_STORAGE_ZONE_B }}
```

## Inputs

| Input | Required | Default | |
| --- | --- | --- | --- |
| `api-key` | yes | | Bunny account API key |
| `pull-zone-id` | yes | | Pull zone serving the site |
| `storage-zone-a` | yes | | ID of the first storage zone |
| `storage-zone-b` | yes | | ID of the second storage zone |
| `storage-endpoint` | no | `storage.bunnycdn.com` | Storage API hostname (regional zones) |
| `directory` | no | `dist` | Local directory to deploy |

The pull zone must currently serve storage zone A or B, otherwise the action fails.

## Notes

- Needs Node 22.18+ on the runner (it runs `deploy.ts` natively); GitHub-hosted runners have it.
- Run deploys one at a time (e.g. a `concurrency` group): two simultaneous runs would both pick the same idle zone.
- The pull zone update sends `OriginType: 2` together with `StorageZoneId`; without it Bunny can accept the request but not apply it, which is why the switch is verified afterwards.
