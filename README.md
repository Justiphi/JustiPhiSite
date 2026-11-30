# JustiPhiSite

## Deployment

The site runs behind a shared Caddy reverse proxy that handles HTTPS. Caddy reaches the `justiphi` container over the external Docker network `proxy`; the site publishes no host ports.

1. Create the shared network (once per server):

   ```sh
   docker network create proxy
   ```

2. Create `/opt/caddy/sites/justiphi.caddy` for the Caddy project:

   ```
   justiphi.co.nz {
       reverse_proxy justiphi:8080
   }
   ```

3. Put the database connection string in an env file (never commit it):

   ```
   ConnectionStrings__DefaultConnection=Server=...;Database=...;User Id=...;Password=...;TrustServerCertificate=True
   ```

   By default this is `.env` next to `docker-compose.yaml`. To keep it elsewhere, set `JUSTIPHI_ENV_FILE` when running Compose (step 4). The file is required: Compose refuses to start if it is missing.

4. Build and start the site:

   ```sh
   docker compose up -d
   ```

   Or, with the env file somewhere else:

   ```sh
   JUSTIPHI_ENV_FILE=$HOME/prod.env docker compose up -d
   ```

   Use the same prefix for later `docker compose` commands (`down`, `logs`, etc.) so they resolve the same file.

Pending EF Core migrations are applied automatically when the container starts.
