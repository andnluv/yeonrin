# Third-party notice: SillyTavern

YEONRIN v0.3 BETA English A is a compatible preset for SillyTavern, not the SillyTavern application. The approved A candidate remains unchanged. The following defaults were identified by comparing it with the official SillyTavern v1.20.2 source:

- Source: SillyTavern v1.20.2, https://github.com/SillyTavern/SillyTavern/tree/1.20.2
- Default preset: https://github.com/SillyTavern/SillyTavern/blob/1.20.2/default/content/presets/openai/Default.json
- Related source: https://github.com/SillyTavern/SillyTavern/blob/1.20.2/public/scripts/openai.js and https://github.com/SillyTavern/SillyTavern/blob/1.20.2/public/scripts/PromptManager.js
- Matching text fields: new_chat_prompt, new_group_chat_prompt, new_example_chat_prompt, continue_nudge_prompt, group_nudge_prompt; matching enhanceDefinitions prompt (not present in the active prompt order). Common marker identifiers, empty default prompts and format settings are compatibility fields.
- Upstream license: GNU Affero General Public License version 3 (AGPL-3.0), exact upstream license at https://github.com/SillyTavern/SillyTavern/blob/1.20.2/LICENSE, included as COPYING-SILLYTAVERN.txt.

The creator's usage terms do not apply to upstream material or remove any rights conferred by the original license. The full upstream source and license are identified above. No claim of ownership or relicensing of upstream content is made. The question of whether a particular combination is a derivative or an independent aggregate must be judged by the applicable license and law; this notice is not a legal clearance or determination. Do not label the entire mixed-content JSON as exclusively subject to the custom terms, nor assert that the entire preset is automatically AGPL solely because it is compatible with SillyTavern.

This is an independent project, not endorsed by SillyTavern.
