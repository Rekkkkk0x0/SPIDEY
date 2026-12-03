# oxo cloud update channel

The live index and versioned UI assets are published on the oxo-cloud-assets branch. The copy of releases.json on main is for previously distributed launchers.

Publish validated UI and feature assets to the dedicated branch first. Pin each edition to the immutable asset commit, then update the live manifest and the mirror on main. Purge both mutable CDN manifest URLs after publishing. Keep this branch limited to active phone releases to stay below the CDN package size limit.

Current release: 0.971. The obsolete 1.x development release series is retired. Do not publish private data or credentials here.
