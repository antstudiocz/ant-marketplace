# Laravel and Filament

Inspect the Dockerfile, entrypoint, Filament asset build, enabled panels, queue and scheduler configuration. Run only the required long-lived roles as services of the [same Stack](workflow.md#stack-definition), usually sharing one GitLab-built image digest.

- Route traffic to the HTTP service on its actual port (for example FrankenPHP on `8080` or Octane on `8000`). Verify a panel route and assets when Filament is present.
- Use the entrypoint's exact `CONTAINER_ROLE` values or the repository's explicit commands (such as `php artisan horizon` and `php artisan schedule:work`). Give workers time to drain. Keep one scheduler with stop-first replacement unless the project proves safe concurrent execution.
- Preserve the environment's `APP_KEY`. Check `APP_ENV`, `APP_DEBUG=false` outside local development, `APP_URL`, runtime server settings and the DB, Redis and integration keys each role reads.
- Check `FILESYSTEM_DISK`, R2 or S3-compatible settings and the actual upload path. For Filament, trace Livewire's temporary upload disk and directory separately from final storage against the [HTTP overlap requirements](workflow.md#continuous-public-http-availability). If roles share a named volume such as `/app/storage/app/public`, verify that each sees the same data across placements and redeploys. Follow [storage and recovery](workflow.md#storage-backups-and-recovery).

## Release order

1. Publish the new image. Check schema, queue payload and scheduler compatibility across old and new code. Prefer additive migrations and defer incompatible removals. If compatibility is uncertain, stop rolling updates and prepare a separately approved cutover and recovery plan.
2. Run an approved migration from that **new digest** as a [one-shot job](workflow.md#stack-definition) with database connectivity. Verify the migration command from the entrypoint (for example `migrate` versus `migration`). Require successful exit and schema verification before rollout. If the application migrates at startup, resolve that conflict first. Each data operation needs its own scope and approval. Never infer production seed data from demo fixtures.
3. Roll out the HTTP role, then replace workers and scheduler and verify their running digests, readiness, queue processing, scheduler activity and any frontend cache. Swarm can update services concurrently. Where ordering matters, stage the service pins and verify each phase before advancing. Follow the [shared rollback checks](workflow.md#deployment-verification-and-rollback).
