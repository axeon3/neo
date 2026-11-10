Document Overview
Property	Value
Document Name	com.github.teamaxe/neo-t
SPDX Version	SPDX-2.3
Data License	CC0-1.0
Document Namespace	https://spdx.org/spdxdocs/protobom/32238048-a7bc-4b2a-9caf-a170452f5743
Creation Date	2026-11-10T07:22:47Z
Generation Tools	protobom-v0.0.0 & GitHub.com-Dependency-Graph
Target Repository	teamaxe/neo-t (main branch)
Total Components	32 packages (1 Root application, 21 NPM dependencies, 10 GitHub Actions)
2. Technology Stack & Architectural Summary

The project is a full-stack TypeScript/JavaScript application featuring a modern React frontend, an Express-based server, generative AI integrations, and a GitHub Actions CI/CD pipeline:

    Frontend / UI:

        Core: React 19 (react, react-dom, @types/react, @types/react-dom)

        Styling: Tailwind CSS v4 (tailwindcss, @tailwindcss/vite, autoprefixer)

        Animation & UI Icons: Motion (motion), Lucide (lucide-react)

        Build Tooling: Vite (vite, @vitejs/plugin-react, esbuild)

    Backend & Runtime:

        Server: Express (express, @types/express)

        Security Middleware: helmet (HTTP headers), express-rate-limit (request throttling)

        Config & Execution: dotenv, tsx (TypeScript executor), typescript, @types/node

    AI Capabilities:

        @google/genai (Google Gen AI SDK)

    CI/CD & DevSecOps Workflows:

        Code Scanning: GitHub CodeQL (init, autobuild, analyze)

        Dependency Analysis: Red Hat CRDA (crda, openshift-tools-installer)

        Hosting / Deployment: GitHub Pages (configure-pages, upload-pages-artifact, deploy-pages)

3. Component Inventory
4. 
NPM Packages (21)
Package	Version Requirement	Concluded License	Package URL (purl)	Role / Category
react	^19.0.1	MIT	pkg:npm/react@%5E19.0.1	UI Framework
react-dom	^19.0.1	MIT	pkg:npm/react-dom@%5E19.0.1	React DOM renderer
@types/react	^19.3.0	MIT	pkg:npm/%40types/react@%5E19.3.0	TypeScript definitions
@types/react-dom	^19.3.0	MIT	pkg:npm/%40types/react-dom@%5E19.3.0	TypeScript definitions
vite	^8.3.0	MIT	pkg:npm/vite@%5E8.3.0	Frontend bundler
@vitejs/plugin-react	^6.1.1	MIT	pkg:npm/%40vitejs/plugin-react@%5E6.1.1	Vite React plugin
esbuild	^0.25.0	MIT	pkg:npm/esbuild@%5E0.25.0	JavaScript/TypeScript bundler
tailwindcss	^4.3.3	MIT	pkg:npm/tailwindcss@%5E4.3.3	Utility-first CSS
@tailwindcss/vite	^4.3.3	MIT	pkg:npm/%40tailwindcss/vite@%5E4.3.3	Tailwind Vite integration
autoprefixer	^10.4.21	MIT	pkg:npm/autoprefixer@%5E10.4.21	PostCSS CSS prefixes
motion	^12.23.24	MIT	pkg:npm/motion@%5E12.23.24	Animations
lucide-react	^0.546.0	ISC	pkg:npm/lucide-react@%5E0.546.0	Icon library
express	^4.21.2	MIT	pkg:npm/express@%5E4.21.2	Web API framework
@types/express	^4.17.21	MIT	pkg:npm/%40types/express@%5E4.17.21	TypeScript definitions
helmet	^8.3.0	MIT	pkg:npm/helmet@%5E8.3.0	Security headers
express-rate-limit	^8.7.1	MIT	pkg:npm/express-rate-limit@%5E8.7.1	API rate limiting
dotenv	^17.2.3	BSD-2-Clause	pkg:npm/dotenv@%5E17.2.3	Environment variable loader
tsx	^4.21.0	MIT	pkg:npm/tsx@%5E4.21.0	TypeScript execution engine
typescript	^7.0.2	Apache-2.0	pkg:npm/typescript@%5E7.0.2	TypeScript compiler
@types/node	^22.14.0	MIT	pkg:npm/%40types/node@%5E22.14.0	Node.js type definitions
@google/genai	^2.4.0	Apache-2.0	pkg:npm/%40google/genai@%5E2.4.0	Google Gen AI SDK
GitHub Actions (10)
Action	Version / Ref	Package URL (purl)	Purpose
actions/checkout	11bd71901bbe5b1630ceea73d27597364c9af683	pkg:githubactions/actions/checkout@11bd71...	Git repository checkout (pinned commit)
actions/checkout	4.*.*	pkg:githubactions/actions/checkout@4.%2A.%2A	Git repository checkout (semantic range)
github/codeql-action/init	2ccf3471526adff2a2bc78fdba064938f198e2b2	pkg:githubactions/github/codeql-action/init@2ccf...	Initialize CodeQL scanner
github/codeql-action/autobuild	2ccf3471526adff2a2bc78fdba064938f198e2b2	pkg:githubactions/github/codeql-action/autobuild@2ccf...	Build code for scanning
github/codeql-action/analyze	2ccf3471526adff2a2bc78fdba064938f198e2b2	pkg:githubactions/github/codeql-action/analyze@2ccf...	Execute CodeQL analysis
redhat-actions/openshift-tools-installer	1.*.*	pkg:githubactions/redhat-actions/openshift-tools-installer@1.%2A.%2A	Install OpenShift / CRDA dependencies
redhat-actions/crda	1.*.*	pkg:githubactions/redhat-actions/crda@1.%2A.%2A	CodeReady Dependency Analytics scan
actions/upload-pages-artifact	3.*.*	pkg:githubactions/actions/upload-pages-artifact@3.%2A.%2A	GitHub Pages artifact upload
actions/configure-pages	5.*.*	pkg:githubactions/actions/configure-pages@5.%2A.%2A	GitHub Pages configuration
actions/deploy-pages	5.*.*	pkg:githubactions/actions/deploy-pages@5.%2A.%2A	GitHub Pages deployment
5. License & Compliance Breakdown
License	Component Count	Distribution	Risk Level
MIT	17	53.1%	Low (Permissive)
Apache-2.0	2	6.3%	Low (Permissive with patent grant)
BSD-2-Clause	1	3.1%	Low (Permissive)
ISC	1	3.1%	Low (Permissive)
NOASSERTION / Unspecified	11 (10 Actions + Root)	34.4%	Informational

    Legal Risk: Minimal. All resolved dependencies use standard, highly permissive open-source licenses (MIT, Apache-2.0, BSD-2-Clause, ISC). No copyleft (e.g., GPL/AGPL) licenses are present.

6. Supply Chain & Configuration Observations

    Dual / Inconsistent Action Pinning:

        actions/checkout is declared both with a pinned commit SHA (11bd7190...) and with a floating range (4.*.*).

        For supply-chain security best practices, standardize all GitHub Actions on immutable commit SHAs.

    DevSecOps Integration:

        The repository includes both GitHub CodeQL static analysis and Red Hat CodeReady Dependency Analytics (CRDA), providing static security scanning and software composition analysis


