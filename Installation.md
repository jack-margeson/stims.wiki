# STIMS Installation 

## For users

Streamlined installation script and Docker container setups coming soon.


## For developers

For developers--the STIMS project is organized in a monorepo (the one you're viewing right now). To get a working local build:
- Angular, frontend - port 4200) 
   - `bun run start` in the root directory
   - Ports: 4200
- Node.JS, middleware/API 
   - `bun run index.ts` in the /middleware directory 
   - Ports: 3000 for server, 3000/docs for Swagger
- PostgreSQL, backend/database
   - `docker compose up -d --build` in the /sql directory 
   - Ports: 5432 for PostgreSQL, 8080 for Adminer
