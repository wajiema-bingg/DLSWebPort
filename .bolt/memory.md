# Project memory

## Product intent & audience

- Unity WebGL game project: "Digital Logic Sim" (digital logic simulator)
- Goal: self-contained local deployment running entirely from project files, no external CDN/hosts
- Audience: likely developers/learners experimenting with digital logic circuits in-browser

## Brand personality & voice

- Minimal documentation tone; utility-focused descriptions
- References "Digital Logic Sim" as the product name

## Visual design & UX direction

- Single HTML page hosting the Unity WebGL canvas/player
- No custom UI beyond Unity's built-in WebGL loader/progress UI inferred
- Responsive/full-window canvas typical of Unity WebGL templates (assumed)

## Decisions, constraints & rationale

- Switched game loading from GitHub CDN to local project Build folder for full offline/self-contained operation
- Loader confirmed compatible with `.unityweb` compressed file format (no format/format-mismatch change needed)
- All engine, data, and graphics files served from local Build directory

## Open questions & assumptions

- Assuming the Build folder contains the complete compressed `.unityweb` asset set
- Unconfirmed whether a specific Unity WebGL template is in use (default vs custom)
- No known deployment target beyond local/self-contained; hosting/serve requirements (e.g., correct MIME types for Unity WebGL) not yet discussed