# AURVÉN Motors

A fictional 1,650 hp hypercar, presented as a cinematic scroll experience:
Minar-e-Pakistan at night, the door opening, a live 3D garage with a 360° spin,
launch control and telemetry.

Static site served by a Cloudflare Worker (static assets only, no server code).

## Structure

- `public/` – everything that is served (HTML, images, the Draco-compressed 3D model, scripts, fonts)
- `public/_headers` – long-lived caching for content-hashed files in `/assets/`
- `wrangler.jsonc` – Worker name `aurvenmotors`, serves `./public`

## Deploy

```
npx wrangler deploy
```

Or connect this repo to the Worker in the Cloudflare dashboard (Workers Builds) and every push to `main` deploys.

## Credits

3D model: “Car Concept” by Eric Chadwick, Darmstadt Graphics Group (CC BY 4.0), based on a
public-domain model by Unity Fan. Recoloured and rebadged as AURVÉN.
Photographs are AI-generated. AURVÉN is a concept, not a real company.

Designed & developed by VIZELUNA.
