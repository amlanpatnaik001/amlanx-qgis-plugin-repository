ARVISX — Intelligent Geospatial Assistant
JARVISX — Justified AI for Remote Virtual Intelligence System
Your Intelligent Geospatial Assistant.

JARVISX is a QGIS-native AI geospatial assistant that combines model-provider connectivity, PyQGIS tools, controlled GIS execution, telecom/fiber intelligence, plugin integration, workflow automation, project memory and analytics.

<sub>Release: 0.6.0 · QGIS package ID: GIS_AI_Copilot · Category: Vector · Experimental release</sub>
Install from AMLAN-X
Add the AMLAN-X QGIS Plugin Repository in QGIS:

https://amlanpatnaik001.github.io/amlanx-qgis-plugin-repository/plugins.xml

In QGIS, open Plugins → Manage and Install Plugins → Settings → Plugin Repositories → Add, paste the URL, save, then search for JARVISX. This release is marked experimental in metadata.txt; enable display of experimental plugins in the Plugin Manager if it is filtered out.

The repository release archive is:

plugins/GIS_AI_Copilot/GIS_AI_Copilot.0.6.0.zip

The ZIP contains exactly one plugin folder named GIS_AI_Copilot, with metadata.txt at its root. Keep that internal folder name unchanged when installing manually.
Main capabilities
- AI agent and model providers: OpenAI-compatible endpoints, OpenRouter, Anthropic, Gemini, Ollama, LM Studio and custom endpoints; connection tests, model discovery, streaming, tool calling and context management.
- Project Intelligence: read-only project, layer, provider, CRS and field-schema reports.
- Telecom Intelligence: Fiber Cable / Slackloop matching, F2 cable checks, configurable ribbon-count divisibility and FDA/service-boundary containment checks.
- Fiber Network Intelligence: read-only endpoint graph, connected components, dangling endpoints, junctions, isolated features, undirected trace and capacity summaries using explicitly selected numeric fields.
- Plugin Intelligence Center 2.0 + SDK: installed plugin and Processing inventory, discoverable menu commands, QGIS plugin-error visibility and opt-in session-scoped third-party tool registration.
- GIS Automation Studio 2.0: declarative Processing/read-only tool workflows, validation, prior-step references, conditional branches and stop/continue handling.
- JARVIS Project Memory: project-identity-scoped user-approved rules, layer/field conventions, workflow notes and context.
- Analytics & Report Studio: bounded numeric/category summaries and local HTML, JSON and CSV report generation.
- Controlled execution: reviewable plans, Apply/Cancel, approval gates, verification, audit records and best-effort undo for supported vector edits.
Safety and data handling
- Model-requested writes are staged in a visible plan. Destructive operations require explicit confirmation; Auto mode remains limited by each tool's policy.
- The opt-in Plugin SDK exposes third-party callbacks as external effects. Registrations are session-scoped and pass through JARVISX's approval pipeline.
- Declarative workflows accept JSON definitions, not Python source or arbitrary shell commands. Processing workflows can leave outputs from earlier successful steps if a later step fails; generic rollback is not promised.
- The dedicated run_python tool is an external/network-capable escape hatch, requires review and is not rollback-safe.
- Undo is provider- and operation-dependent. It is not a database transaction or a substitute for backups.
- API keys are handled through the QGIS Authentication Manager. Usage telemetry is disabled in this JARVISX build.
- When a cloud model provider is selected, project context sent to that provider leaves the local machine. Use an appropriate local model/provider for data that must remain local.
- Project Memory is profile-local and only stores items added or approved by the user. Do not store credentials, secrets or raw datasets.
Fiber and telecom interpretation limits
Fiber graph tools trace undirected geometric connectivity; they do not infer optical signal direction. Capacity is calculated only from numeric fields selected by the user; it is not inferred from cable-name text. Coordinate tolerance is interpreted in the layer CRS map units. Telecom defaults reflect the owner's workflow conventions and should be checked against the project's schema and QC standards.
Compatibility
The package declares:
Item	Declared target
Minimum QGIS	3.40
Maximum metadata target	4.99
Qt/PyQt	QGIS-provided qgis.PyQt abstraction; Qt 5 / PyQt5 and Qt 6 / PyQt6 compatibility paths
This release does not claim QGIS 2.x or QGIS 3.0–3.38 compatibility. A maximum metadata value of 4.99 is a declared target, not proof of runtime support across every QGIS 4 build. Test the exact QGIS, Qt, provider and plugin combinations before production deployment. Static compilation and pure-Python tests do not certify all GUI or provider behaviours.
Validation
The package includes 58 pure-Python/contract tests. The source package's automated test suite passed during this packaging check. Runtime testing in the target QGIS installations and representative vector/database providers remains a separate requirement.
License and upstream attribution
JARVISX is a derivative work distributed under GNU General Public License v3.0 (GPL-3.0). It incorporates and adapts source from the user-supplied AI Agent QGIS plugin v0.4.7 by mzarov. The upstream license and copyright notices are retained in LICENSE, jarvis_engine/LICENSE and UPSTREAM_NOTICES.md.

Lucide glyphs and provider logos retain their respective third-party notices and ownership. The AMLAN-X copyright notice does not claim ownership of upstream source, third-party logos or third-party assets.

See COPYRIGHT.md, COPYRIGHT.txt, UPSTREAM_NOTICES.md and LICENSE inside the release archive.
Links
- AMLAN-X QGIS Plugin Repository
- Plugin folder and releases
- Report an issue
- QGIS plugin repository feed
Copyright
Copyright © 2077 Amlan Patnaik. All rights reserved.

This notice applies to the JARVISX name and branding, original visual identity, integration, configuration, documentation and original JARVISX contributions by Amlan Patnaik. It does not replace upstream or third-party copyright notices. Distribution of this derivative remains subject to GPL-3.0.
