# Set up Idea Flows in one Codex chat

Send this repository link to Codex in the desktop app and ask it to install the Hook, create your private Idea Flows Site, and connect the two. Run the chat on the machine where your local Codex projects live. The workflow needs Sites access, Node 20+, and Python 3.9+. The packaged Hook commands target macOS and Linux.

## For the Codex agent

1. **Select the project to track.** Use the directory the user named, or ask which directory to track. Use the current workspace when the user has explicitly selected it for tracking. Reuse an existing enrollment for that directory. Check that Sites is available before creating anything.
2. **Install the published Hook.** Check `codex plugin list --json` and reuse Idea Flows 0.3.1 or later if it provides `connect-site` and the native Hooks inventory shows its two lifecycle hooks. This preview uses the matching Hook branch. For a fresh install, run:

   ```sh
   codex plugin marketplace add patrlean/idea-flows-hook --ref codex/single-link-setup
   codex plugin add idea-flows@idea-flows-tools --json
   ```

   Use the installed path returned by Codex to locate `scripts/idea_flows.py`. Run its `init` command and enroll the selected directory with `enroll --id <stable-id> --name <project-name> --cwd <absolute-directory>`. If the installed version needs an upgrade, preserve the existing settings and explain the upgrade before changing the marketplace. This preview uses a native `.codex-plugin/plugin.json` manifest because Codex CLI 0.172.0 installs the portable package but skips its lifecycle hooks.
3. **Create and publish the private Site.** Follow [DEPLOY.md](DEPLOY.md) and the Sites skill. Keep the private Site checkout and its deployment ID separate from the public source. Reuse the intended Site on retry after confirming the project ID, ownership and access. Set a unique random `IDEA_SYNC_SECRET` as a Sites runtime secret before deployment if the Site is new. Preserve an existing Site secret. For an existing Site whose key cannot be recovered, ask before replacing it because existing integrations may use it.
4. **Connect the Hook to the deployed Site.** Confirm the Site is owner-private and its deployment succeeded. In the authenticated Sites connection, retrieve the supported service-access credential for that same Site. Call the installed `python3 <installed-path>/scripts/idea_flows.py connect-site`. Pass one JSON line on stdin through a non-echoing bridge. A terminal session displays its input-hidden prompt.

   ```json
   {"siteUrl":"https://YOUR-OWN-SITE.chatgpt.site","syncSecret":"YOUR_RUNTIME_SECRET","siteBearer":"YOUR_SITES_SERVICE_TOKEN"}
   ```

   Pass the raw service token without a bearer prefix. Keep real values out of chat, shell arguments, logs, and repositories. The command verifies the Site before writing a private credential file beside the Hook configuration. Repeat against the same Site to update its credentials. If supported service access or private stdin transfer is unavailable, report that the Site and Hook have been set up separately and name what blocks the connection.
5. **Have the user review and trust the Hook.** In the desktop app, use **Review hooks** in the composer or **Settings → Hooks**. In the CLI, use `/hooks`. Review and trust the plugin's `UserPromptSubmit` and `Stop` hooks. Open a new chat in the enrolled directory so the trusted hooks load. If the plugin is not yet visible, reopen the app and check again.
6. **Verify receipt.** With the user's agreement, ask for a short, fictional project update in the enrolled chat. Confirm that the native Hook ran and the expected card appeared on the private board. If publication or synchronization fails, report the last completed step and continue from there. A manual API request or a simulated lifecycle event only verifies the transport. Report native activation separately.

Only progress recorded after the Site is connected is sent by this setup. Prior local records stay local. An existing custom webhook or a connection to another Site requires the user's decision before changing the destination.
