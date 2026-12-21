# Immich v4 Upgrade

## 1. Testen auf einer Kopie (`v4-test.yaml`)

Klont `library`, `database`, `generated` und `model-cache` (CoW, kaum Platzbedarf),
`external` wird nur lesend eingehängt. Prod läuft unverändert weiter.

1. Platz prüfen: Für `pg_upgrade` muss die DB zweimal in das 5-Gi-PVC passen (DB ≤ ca. 2,3 GiB)
   ```
   kubectl -n default exec deploy/immich -c database -- du -sh /var/lib/postgresql/data/pgdata
   ```
2. Starten und das Upgrade abwarten (`Major upgrade 16 -> 19 complete`)
   ```
   kubectl apply -f kubernetes/apps/default/immich/v4-test.yaml
   kubectl -n default logs -f deploy/immich-v4 -c database
   ```
3. Öffnen: `kubectl -n default port-forward svc/immich-v4 2283`, dann http://localhost:2283
4. Prüfen: Login, Fotos und Thumbnails, Smart Search auf Deutsch, Gesichter, Admin-Einstellungen
5. Aufräumen (löscht auch die Klon-PVCs)
   ```
   kubectl delete -f kubernetes/apps/default/immich/v4-test.yaml
   kubectl -n default get pvc
   ```

## 2. Echtes Upgrade (`app.yaml`)

1. Die Änderungen aus `v4-test.yaml` übernehmen:
   - `immich-server` und `immich-machine-learning` auf `v4.x`
   - Postgres-Tag `19-vectorchord1.5.0-upgrade`
   - `PGDATA` entfernen, `PGDATAOLD: /var/lib/postgresql/data/pgdata` setzen
   - Startup-Probe für `database`, sonst beendet die Liveness-Probe das Upgrade
   - `/cache` im `server` einhängen (in v4 empfohlen)
2. Committen, Flux deployt, Logs wie oben verfolgen
3. Wenn alles läuft, in einem zweiten Commit: Postgres-Tag `19-vectorchord1.5.0`, `PGDATAOLD` entfernen
4. Später `/var/lib/postgresql/data/pgdata.bak` löschen. Bis dahin ist das der Rollback auf pg16.
