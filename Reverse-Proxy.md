# Reverse Proxy Configuration

Configure reverse proxies (Traefik, Nginx, Caddy) to expose MyGarage with HTTPS, custom domains, and enhanced security.

---

## Why Use a Reverse Proxy?

- ✅ **HTTPS/SSL** - Encrypt traffic with Let's Encrypt certificates
- ✅ **Custom Domain** - Access via `mygarage.example.com` instead of `IP:8686`
- ✅ **Authentication** - Add external auth layer (Authelia, oauth2-proxy)
- ✅ **Load Balancing** - Distribute traffic across multiple instances
- ✅ **Security Headers** - HSTS, CSP, X-Frame-Options
- ✅ **Rate Limiting** - Protect against brute-force attacks
- ✅ **Access Logs** - Centralized logging and monitoring

---

## Serving Under a Subpath

By default MyGarage is served at the root of its domain (`https://mygarage.example.com/`). To serve it under a subpath instead (e.g. `https://home.example.com/mygarage/`), set **`MYGARAGE_ROOT_PATH=/mygarage`** and put a prefix-stripping proxy in front. No image rebuild is needed — the app injects the base path at runtime, and OIDC redirects, the PWA, media, and deep links all follow the prefix.

### nginx (subpath)

```nginx
location = /mygarage { return 308 /mygarage/; }   # bare prefix -> trailing slash
location /mygarage/ {
    proxy_pass http://mygarage:8686/;             # trailing slash strips /mygarage
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
}
```

### Traefik (subpath)

```yaml
# Traefik dynamic config — the router MUST attach the strip middleware, plus a
# redirect so the bare /mygarage lands inside the /mygarage/ service-worker scope.
http:
  routers:
    mygarage:
      rule: "Host(`example.com`) && PathPrefix(`/mygarage`)"
      middlewares: ["mygarage-bare-redirect", "mygarage-strip"]
      service: mygarage
  middlewares:
    mygarage-bare-redirect:
      redirectRegex:
        regex: "^(https?://[^/]+)/mygarage$"
        replacement: "${1}/mygarage/"
        permanent: true
    mygarage-strip:
      stripPrefix:
        prefixes: ["/mygarage"]
```

**OIDC:** register the redirect URI with the prefix in the full path — `https://example.com/mygarage/api/auth/oidc/callback`.

---

## Traefik Configuration

### Overview

Traefik is a modern reverse proxy designed for Docker environments.

**Advantages**:
- Auto-discovery of Docker containers
- Automatic Let's Encrypt certificates
- Native Docker label configuration
- Built-in dashboard

### Docker Compose with Traefik Labels

**Full Example**:

```yaml
services:
  mygarage:
    image: ghcr.io/homelabforge/mygarage:latest
    container_name: mygarage
    volumes:
      - ./data:/data
    networks:
      - traefik-proxy
    labels:
      # Enable Traefik
      - "traefik.enable=true"

      # HTTP Router
      - "traefik.http.routers.mygarage.rule=Host(`mygarage.example.com`)"
      - "traefik.http.routers.mygarage.entrypoints=https"
      - "traefik.http.routers.mygarage.tls=true"
      - "traefik.http.routers.mygarage.tls.certresolver=letsencrypt"

      # Service (backend)
      - "traefik.http.services.mygarage.loadbalancer.server.port=8686"

      # Middleware (optional - security headers)
      - "traefik.http.routers.mygarage.middlewares=mygarage-headers"
      - "traefik.http.middlewares.mygarage-headers.headers.stsSeconds=31536000"
      - "traefik.http.middlewares.mygarage-headers.headers.stsIncludeSubdomains=true"
      - "traefik.http.middlewares.mygarage-headers.headers.stsPreload=true"
      - "traefik.http.middlewares.mygarage-headers.headers.forceSTSHeader=true"

      # HTTP to HTTPS redirect
      - "traefik.http.routers.mygarage-http.rule=Host(`mygarage.example.com`)"
      - "traefik.http.routers.mygarage-http.entrypoints=http"
      - "traefik.http.routers.mygarage-http.middlewares=https-redirect"
      - "traefik.http.middlewares.https-redirect.redirectscheme.scheme=https"
      - "traefik.http.middlewares.https-redirect.redirectscheme.permanent=true"
    restart: unless-stopped

networks:
  traefik-proxy:
    external: true
```

**Traefik Static Configuration** (`traefik.yml`):

```yaml
entryPoints:
  http:
    address: ":80"
  https:
    address: ":443"

certificatesResolvers:
  letsencrypt:
    acme:
      email: you@example.com
      storage: /letsencrypt/acme.json
      httpChallenge:
        entryPoint: http

providers:
  docker:
    exposedByDefault: false
```

### Traefik with Authelia (SSO)

Add external authentication with Authelia:

```yaml
labels:
  # Existing labels...

  # Add Authelia middleware
  - "traefik.http.routers.mygarage.middlewares=authelia@docker"
```

Users must authenticate via Authelia before accessing MyGarage (even if MyGarage uses `auth_mode=none`).

---

## Nginx Configuration

### Overview

Nginx is a battle-tested reverse proxy with extensive documentation.

**Advantages**:
- Highly stable and performant
- Rich ecosystem of modules
- Fine-grained control
- Proven at scale

### Basic Nginx Configuration

**`/etc/nginx/sites-available/mygarage.conf`**:

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name mygarage.example.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/mygarage.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mygarage.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Proxy to MyGarage
    location / {
        proxy_pass http://localhost:8686;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (if needed in future)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # Logs
    access_log /var/log/nginx/mygarage-access.log;
    error_log /var/log/nginx/mygarage-error.log;
}

# HTTP to HTTPS redirect
server {
    listen 80;
    listen [::]:80;
    server_name mygarage.example.com;
    return 301 https://$host$request_uri;
}
```

**Enable Site**:
```bash
sudo ln -s /etc/nginx/sites-available/mygarage.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Nginx with Let's Encrypt (Certbot)

**Install Certbot**:
```bash
sudo apt install certbot python3-certbot-nginx
```

**Obtain Certificate**:
```bash
sudo certbot --nginx -d garage.example.com
```

Certbot automatically:
- Obtains SSL certificate
- Updates Nginx configuration
- Sets up auto-renewal

**Verify Auto-Renewal**:
```bash
sudo certbot renew --dry-run
```

---

## Caddy Configuration

### Overview

Caddy is a modern web server with automatic HTTPS.

**Advantages**:
- Automatic Let's Encrypt certificates (zero config)
- Simple configuration syntax
- Built-in security defaults
- No separate certbot needed

### Basic Caddy Configuration

**`Caddyfile`**:

```
garage.example.com {
    reverse_proxy localhost:8686
}
```

**That's it!** Caddy automatically:
- Obtains Let's Encrypt certificate
- Configures HTTPS
- Redirects HTTP to HTTPS
- Sets security headers

### Advanced Caddy Configuration

**`Caddyfile` with custom settings**:

```
mygarage.example.com {
    # Reverse proxy
    reverse_proxy localhost:8686 {
        header_up X-Real-IP {remote}
        header_up X-Forwarded-For {remote}
        header_up X-Forwarded-Proto {scheme}
    }

    # Security headers
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
        X-Content-Type-Options "nosniff"
        X-Frame-Options "SAMEORIGIN"
        X-XSS-Protection "1; mode=block"
        Referrer-Policy "strict-origin-when-cross-origin"
    }

    # Logs
    log {
        output file /var/log/caddy/mygarage-access.log
        format json
    }
}
```

### Caddy with Authelia

**`Caddyfile`**:

```
mygarage.example.com {
    # Forward auth to Authelia
    forward_auth authelia:9091 {
        uri /api/verify?rd=https://auth.example.com
        copy_headers Remote-User Remote-Groups Remote-Name Remote-Email
    }

    reverse_proxy localhost:8686
}
```

---

## HAProxy Configuration

### Overview

HAProxy is an enterprise-grade load balancer and reverse proxy.

**Use Case**: Load balancing across multiple MyGarage instances (high availability).

### Basic HAProxy Configuration

**`/etc/haproxy/haproxy.cfg`**:

```
frontend mygarage-frontend
    bind *:443 ssl crt /etc/haproxy/certs/mygarage.example.com.pem
    default_backend mygarage-backend

backend mygarage-backend
    balance roundrobin
    option httpchk GET /health
    http-request set-header X-Forwarded-Proto https
    server mygarage1 192.168.1.10:8686 check
    server mygarage2 192.168.1.11:8686 check
```

---

## External Authentication (Authelia, oauth2-proxy)

### Authelia with Traefik

**Authelia Docker Compose**:

```yaml
services:
  authelia:
    image: authelia/authelia:latest
    container_name: authelia
    volumes:
      - ./authelia:/config
    environment:
      - TZ=America/New_York
    networks:
      - traefik-proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.authelia.rule=Host(`auth.example.com`)"
      - "traefik.http.routers.authelia.entrypoints=https"
      - "traefik.http.routers.authelia.tls.certresolver=letsencrypt"
      - "traefik.http.middlewares.authelia.forwardauth.address=http://authelia:9091/api/verify?rd=https://auth.example.com"
      - "traefik.http.middlewares.authelia.forwardauth.trustForwardHeader=true"
      - "traefik.http.middlewares.authelia.forwardauth.authResponseHeaders=Remote-User,Remote-Groups,Remote-Name,Remote-Email"

  mygarage:
    # ... existing mygarage config
    labels:
      # Existing labels...
      - "traefik.http.routers.mygarage.middlewares=authelia@docker"
```

**Authelia Configuration** (`authelia/configuration.yml`):

```yaml
jwt_secret: your-authelia-secret
default_redirection_url: https://mygarage.example.com

authentication_backend:
  file:
    path: /config/users_database.yml

access_control:
  default_policy: deny
  rules:
    - domain: mygarage.example.com
      policy: two_factor  # Require 2FA

session:
  secret: your-session-secret
  domain: example.com
```

Now users must authenticate via Authelia (with optional 2FA) before accessing MyGarage.

### oauth2-proxy with Google

**oauth2-proxy Docker Compose**:

```yaml
services:
  oauth2-proxy:
    image: quay.io/oauth2-proxy/oauth2-proxy:latest
    container_name: oauth2-proxy
    command:
      - --http-address=0.0.0.0:4180
      - --upstream=http://mygarage:8686
      - --provider=google
      - --client-id=<google-client-id>
      - --client-secret=<google-client-secret>
      - --cookie-secret=<random-32-char-secret>
      - --email-domain=example.com  # Only allow @example.com emails
      - --redirect-url=https://mygarage.example.com/oauth2/callback
    networks:
      - traefik-proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.oauth2-proxy.rule=Host(`mygarage.example.com`)"
      - "traefik.http.routers.oauth2-proxy.entrypoints=https"
      - "traefik.http.routers.oauth2-proxy.tls.certresolver=letsencrypt"
```

---

## Security Headers Explained

### HSTS (HTTP Strict Transport Security)

Forces browsers to always use HTTPS:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

- `max-age=31536000` - 1 year (browsers remember to use HTTPS)
- `includeSubDomains` - Apply to all subdomains
- `preload` - Allow inclusion in browser HSTS preload list

### X-Content-Type-Options

Prevents MIME type sniffing:

```nginx
add_header X-Content-Type-Options "nosniff" always;
```

### X-Frame-Options

Prevents clickjacking attacks:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
```

- `SAMEORIGIN` - Only allow framing from same domain
- `DENY` - Never allow framing (more restrictive)

### Content Security Policy (CSP)

Controls which resources can be loaded.

MyGarage sends its own Content-Security-Policy on every response, so you do not
need to add one. A second policy set at the proxy is enforced on top of
MyGarage's and can only block more, for example the map tiles.

### Referrer-Policy

Controls how much referrer information is sent:

```nginx
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

---

## Rate Limiting

### Nginx Rate Limiting

Protect against brute-force login attacks:

```nginx
# Define rate limit zone
limit_req_zone $binary_remote_addr zone=mygarage_login:10m rate=5r/m;

server {
    # ... existing config

    # Apply rate limit to auth endpoints
    location /api/auth/login {
        limit_req zone=mygarage_login burst=10 nodelay;
        proxy_pass http://localhost:8686;
        # ... proxy headers
    }
}
```

- `rate=5r/m` - 5 requests per minute
- `burst=10` - Allow bursts up to 10 requests
- `nodelay` - Don't delay excess requests, reject immediately

### Traefik Rate Limiting

```yaml
labels:
  # Rate limit middleware
  - "traefik.http.middlewares.mygarage-ratelimit.ratelimit.average=100"
  - "traefik.http.middlewares.mygarage-ratelimit.ratelimit.burst=50"

  # Apply to router
  - "traefik.http.routers.mygarage.middlewares=mygarage-ratelimit"
```

---

## IP Whitelisting

### Nginx IP Whitelisting

Allow only specific IP addresses:

```nginx
server {
    # ... existing config

    # Allow only these IPs
    allow 192.168.1.0/24;  # Local network
    allow 10.0.0.0/8;      # VPN
    deny all;              # Block everyone else

    location / {
        proxy_pass http://localhost:8686;
        # ... proxy headers
    }
}
```

### Traefik IP Whitelisting

```yaml
labels:
  # IP whitelist middleware
  - "traefik.http.middlewares.mygarage-ipwhitelist.ipwhitelist.sourcerange=192.168.1.0/24,10.0.0.0/8"

  # Apply to router
  - "traefik.http.routers.mygarage.middlewares=mygarage-ipwhitelist"
```

---

## Troubleshooting

### "502 Bad Gateway" (Nginx/Caddy)

**Cause**: MyGarage container not running or wrong port

**Fix**:
```bash
# Check MyGarage is running
docker ps | grep mygarage

# Verify MyGarage is listening on port 8686
curl http://localhost:8686/health

# Check reverse proxy can reach MyGarage
# If using Docker, ensure same network or use container name
```

### "Invalid redirect URI" (OIDC with Reverse Proxy)

**Cause**: OIDC redirect URI doesn't match public URL

**Fix**: MyGarage builds the callback from the request, so make sure the proxy passes `Host` (or `X-Forwarded-Host`) and `X-Forwarded-Proto`. Then open **Settings → System → Configure OIDC** through your public URL and register the **Callback URL** it shows with your provider, e.g. `https://mygarage.example.com/api/auth/oidc/callback` (not localhost).

### SSL Certificate Errors

**Let's Encrypt Rate Limits**:
- 50 certificates per registered domain per week
- 5 duplicate certificates per week

**Fix**:
- Use staging environment for testing: `--staging` (Certbot) or `acme_ca https://acme-staging-v02.api.letsencrypt.org/directory` (Caddy)
- Wait 7 days for rate limit to reset

### "Too Many Redirects"

**Cause**: Redirect loop between reverse proxy and MyGarage

**Fix**:
- Ensure `X-Forwarded-Proto` header is set correctly
- Check both reverse proxy and MyGarage aren't forcing HTTPS redirects

---

## Testing Your Configuration

### SSL Labs Test

Test your HTTPS configuration:

https://www.ssllabs.com/ssltest/analyze.html?d=mygarage.example.com

**Target Grade**: A or A+

### Security Headers Test

https://securityheaders.com/?q=https://mygarage.example.com

**Target Grade**: A or A+

### DNS Propagation Check

https://www.whatsmydns.net/#A/mygarage.example.com

Verify your domain resolves to correct IP globally.

---

## Need Help?

- **Reverse Proxy Issues** - See [Troubleshooting Guide](Troubleshooting.md#reverse-proxy-problems)
- **SSL Certificate Problems** - See [FAQ](FAQ.md#ssl-certificates)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Read the [FAQ](FAQ) or check out [Troubleshooting Guide](Troubleshooting).
