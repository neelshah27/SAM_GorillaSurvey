# Work Log (Simple Notes)

## 2025-02-14
- Added a minimal event-mesh config with two agents in `simple_human_reply.yaml`.
- Wired the gateway to listen on `sam/hackathon/input` and publish to `sam/hackathon/output`.
- Set up `ScenarioAgent` to ask for the scenario, then reply naturally.
- Added `ContextAgent` as an invisible helper to guide tone and intent.
- Documented setup and usage in `README.md`.
- Broker started locally via Docker (ports 8080, 8008).
- Added CLI shim so `sam` entrypoint can import `solace_agent_mesh.cli`.
- Forced a default user identity in the gateway config to bypass auth for local testing.
- Added handler-level `default_user_identity` so the event mesh gateway can authenticate local messages.
- Added Web UI gateway config in webui_human_reply.yaml for chat via http://localhost:8000.
- Set app_base_path to ensure the UI static assets resolve correctly.
- Added a static file path fallback so the Web UI can serve frontend assets in repo layouts.
- Mounted the Web UI at /ui and added a / -> /ui/ redirect to avoid API route clashes.
- Mounted /assets so the Web UI can load JS/CSS when served under /ui.
- Enabled supports_streaming for ScenarioAgent and ContextAgent to allow /api/v1/message:stream.
- Switched Web UI session_service to SQL so streaming session management works.
- Aligned Web UI forced user identity to sam_dev_user to match frontend session handling.
- Added orchestrated Web UI config with OrchestratorAgent + Agent1-4 in orchestrated_webui.yaml.
- Documented how to run the orchestrated Web UI in README.md.
- Switched OrchestratorAgent to general_model to avoid missing planning model env vars.
