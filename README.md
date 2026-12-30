# Waterlab 3D

A browser-based 3D water-system sandbox built with Three.js.

## Run locally

```bash
python -m http.server 8080
```

Open `http://localhost:8080`. The project uses native browser modules and does not require a build step.

## Features

- Create rivers, canals and ponds.
- Connect water bodies with channels or pipes.
- Configure gates, dams, water levels and dimensions.
- Simulate flow, reverse flow, overflow and system water balance.
- Export and import projects as JSON.
- Automatically restore the latest project from local browser storage.

## Tests

Requires Node.js 18+:

```bash
npm test
```

## Model limitations

This is an educational sandbox, not an engineering design tool. Terrain is synthetic, and overflow is tracked as a volume ledger; overland flood propagation across terrain, roads and buildings is not modeled.
