# Graph RAG
Graph RAG is an architecture that uses a graph of entities and their relationships to retrieve relevant information, rather than relying exclusively on semantic similarity between text chunks.

The main problem it solves is that traditional vector-based RAG is good at finding similar information but is not necessarily good at connecting information distributed across multiple documents.

## Why traditional RAG is sometimes insufficient
Imagine you are building an internal insurance assistant with three documents:

- Document A: John purchased insurance policy P123 in 2023.
- Document B: Policy P123 is governed by the Gold insurance plan.
- Document C: The Gold insurance plan covers dental surgery up to €5,000.

The user asks:

Does John's insurance cover dental surgery?

<img width="202" height="150" alt="traditional-rag" src="https://github.com/user-attachments/assets/5c2cd2aa-5e78-4b3e-9a2d-cd1bbec4f4d5" />
<svg font-family="-apple-system-body, ui-sans-serif, -apple-system, system-ui, &quot;Segoe UI&quot;, Helvetica, &quot;Apple Color Emoji&quot;, Arial, sans-serif, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;" font-weight="400" data-d-component="svg" fill="currentColor" style="color:rgb(237, 237, 237)" viewBox="0 0 340 253" width="100%" xmlns="http://www.w3.org/2000/svg"><rect x="65" y="5" width="210" height="32" rx="7" fill="#64748b" fill-opacity=".13" stroke="#64748b"/><text x="170" y="25" text-anchor="middle" font-size="11" fill="currentColor">Does John have dental coverage?</text><path d="M170 37 V54" stroke="currentColor" opacity=".5"/><rect x="105" y="54" width="130" height="32" rx="7" fill="#64748b" fill-opacity=".13" stroke="#64748b"/><text x="170" y="74" text-anchor="middle" font-size="11" fill="currentColor">Query embedding</text><path d="M170 86 V104" stroke="currentColor" opacity=".5"/><rect x="95" y="104" width="150" height="34" rx="7" fill="#64748b" fill-opacity=".13" stroke="#64748b"/><text x="170" y="125" text-anchor="middle" font-size="11" fill="currentColor">Vector similarity search</text><path d="M170 138 V150 H56 V166 M170 150 H284 V166 M170 150 V166" fill="none" stroke="currentColor" opacity=".4"/><rect x="5" y="166" width="102" height="53" rx="6" fill="#16a34a" fill-opacity=".08" stroke="#16a34a" stroke-dasharray="0"/><text x="56" y="185" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Document A</text><text x="56" y="201" font-size="10" text-anchor="middle" fill="currentColor">John / P123</text><text x="56" y="238" font-size="10" text-anchor="middle" fill="#16a34a">Retrieved</text><rect x="119" y="166" width="102" height="53" rx="6" fill="#dc2626" fill-opacity=".08" stroke="#dc2626" stroke-dasharray="4 3"/><text x="170" y="185" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Document B</text><text x="170" y="201" font-size="10" text-anchor="middle" fill="currentColor">P123 / Gold</text><text x="170" y="238" font-size="10" text-anchor="middle" fill="#dc2626">Potentially missed</text><rect x="233" y="166" width="102" height="53" rx="6" fill="#16a34a" fill-opacity=".08" stroke="#16a34a" stroke-dasharray="0"/><text x="284" y="185" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Document C</text><text x="284" y="201" font-size="10" text-anchor="middle" fill="currentColor">Dental coverage</text><text x="284" y="238" font-size="10" text-anchor="middle" fill="#16a34a">Retrieved</text></svg>
