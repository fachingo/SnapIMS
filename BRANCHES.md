# Branch inventory and disposition

The [machine-readable inventory](docs/defrag/snapims-apk-inventory.json) records the pre-candidate remote snapshot for SnapIMS and APK: 13 branch refs, twelve unique commit heads, one open PR, no closed PRs. All branch ownership unknown. Four legacy workstation snapshots have unrelated histories. Two Cursor refs share the exact same head; Pricing_Module is an ancestor. The v0.16 checkpoint is one ahead of desktop main; preserve it. The stale v0.5.1 open PR requires explicit review, no merge as-is. Shopify and infrastructure predecessors remain historical; don't invoke their live paths.

No automated deletion or branch cleanup. Preserve branches and all evidence until the owner approves exact dispositions. Archive recommendations are not authorization. Compare results are scoped to the pre-candidate main; report GitHub comparison ceilings and unrelated histories honestly.
