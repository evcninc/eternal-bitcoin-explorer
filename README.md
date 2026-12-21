# Eternal Bitcoin Explorer (public snapshot)

Static public explorer for Eternal Bitcoin (EBTC). It reads `data.json`,
a snapshot exported from the local node (stats, blocks, transactions,
addresses). No node RPC is exposed.

Snapshot label on the page states the height and export time. The live
explorer arrives with the public seed node.

Refresh the snapshot (node running locally):

```bash
cd ../explorer && python3 export_snapshot.py
```

Deploy: import this repo in Vercel, framework preset **Other**, no build
command. Project name: `eternalbitcoin-explorer`.
