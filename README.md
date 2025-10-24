# n8n with PostgreSQL

A simple Docker Compose setup for running n8n with PostgreSQL database.

## Quick Start

1. **Clone this repository**

   ```bash
   git clone <your-repo-url>
   cd n8n
   ```

2. **Configure environment variables**

   Edit the `.env` file and update the following values for your setup:

   ```env
   # Basic Authentication
   N8N_BASIC_AUTH_USER=admin
   N8N_BASIC_AUTH_PASSWORD=your-secure-password

   # Domain Configuration
   N8N_HOST=your-domain.com
   WEBHOOK_URL=https://your-domain.com/

   # Database Configuration
   POSTGRES_DB=n8n
   POSTGRES_USER=n8n
   POSTGRES_PASSWORD=your-db-password

   # Security
   N8N_ENCRYPTION_KEY=your-encryption-key
   ```

3. **Start the services**

   ```bash
   docker-compose up -d
   ```

4. **Access n8n**

   Open your browser and navigate to `https://your-domain.com` (or `http://localhost:5678` if running locally).

## Configuration

### Required Environment Variables

- `N8N_BASIC_AUTH_USER` - Username for basic authentication
- `N8N_BASIC_AUTH_PASSWORD` - Password for basic authentication
- `N8N_HOST` - Your domain name
- `WEBHOOK_URL` - Full URL for webhooks
- `POSTGRES_PASSWORD` - Database password
- `N8N_ENCRYPTION_KEY` - Encryption key for n8n (generate a secure random string)

### Optional Environment Variables

- `GENERIC_TIMEZONE` - Timezone (default: Asia/Tehran)
- `N8N_PROTOCOL` - Protocol (http/https)
- `N8N_USER_MANAGEMENT_DISABLED` - Disable user management (true/false)

## Services

- **n8n**: Main application (port 5678)
- **PostgreSQL**: Database (port 5432)

## Data Persistence

- n8n data: `n8n_session` volume
- PostgreSQL data: `n8n_postgres_data` volume

## Stopping the Services

```bash
docker-compose down
```

## Backup

To backup your n8n data:

```bash
# Backup PostgreSQL database
docker-compose exec n8n_db pg_dump -U n8n n8n > backup.sql

# Backup n8n files
docker run --rm -v n8n_session:/data -v $(pwd):/backup alpine tar czf /backup/n8n-backup.tar.gz -C /data .
```
