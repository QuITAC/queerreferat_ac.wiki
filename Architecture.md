# Architecture

```mermaid
flowchart LR

    subgraph Proxy
        proxy(reverse proxy <br> traefik)
    end

    subgraph Wordpress
        wp(WP) --- wpdb(WP DB <br> MySQL)
    end

    subgraph Authentik
        auth(Authentik Server) --- authdb(Authentik DB <br> PostgreSQL)
        auth ---authwork(Authentik Worker)
        authwork --- authcache
        auth --- authcache(Authentik Cache <br> redis)
        authwork --- authdb
    end

    subgraph Nextcloud
        nc(nextcloud) --- ncdb(NC DB <br>MariaDB)
        nc --- nccache(NC Cache <br> redis)
    end

    subgraph monitoring
        gf(Monitoring Frontend <br> Grafana) --- loki(Log Aggregator <br> Loki)
        gf --- prom(Metric Database <br> Prometheus) 
    end

    prom --- ne(Metrics exporter <br> node exporter)
    loki --- lokiplug(Loki Docker Plugin <br> Log Collection Plugin)

    auth -- authenticates admins --- wp
    proxy --all unauthenticated users --- wp
    proxy --serves authentication interface--- auth
    proxy --authenticated users requesting internal cloud--- nc

    auth --authenticates users and groups --- nc

    proxy -- serve frontend to authenticated it admins --- gf
    auth --authenticates IT --- gf
    
    Nextcloud -- gets logs --- lokiplug
    Wordpress -- gets logs --- lokiplug
    Authentik -- gets logs --- lokiplug
    Proxy -- gets logs --- lokiplug

```
