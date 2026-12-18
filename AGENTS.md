<!-- tower:mcp:start -->
## Tower MCP Usage

Tower is a virtual file system for code search and symbol lookup. Use workspace-relative paths. Check the connected server's `tools/list` for additional tools.

| Tool | Purpose |
| --- | --- |
| `tower_ast_delete_symbol` | Delete the declaration span of one uniquely resolved symbol through host-applied workspace edits. |
| `tower_ast_find_symbols` | Find precise definition locations for a named symbol of a given kind in a workspace-relative source file. Uses the error-tolerant syntax tree to exclude false positives in comments and string literals. Supports Rust (.rs), Go (.go), and PHP (.php). |
| `tower_ast_get_outline` | Return a structural outline (functions, structs, methods, traits, enums, impl blocks) for a workspace-relative source file. Supports Rust (.rs), Go (.go), and PHP (.php). Returns an unsupported-language result for other file types. |
| `tower_ast_insert_after_symbol` | Insert text immediately after one uniquely resolved symbol through host-applied workspace edits. |
| `tower_ast_insert_before_symbol` | Insert text immediately before one uniquely resolved symbol through host-applied workspace edits. |
| `tower_ast_plan_safe_delete_declaration` | Plan the versioned deletion span of one freshly resolved declaration without applying edits. Used by tower_safe_delete_symbol. |
| `tower_ast_read_symbol` | Read only a named symbol source span from a file — not the whole file. Returns the exact byte slice [start_byte, end_byte) plus kind and start/end rows for each match, ordered by start_byte. Supports optional kind filter to disambiguate same-named symbols of different kinds. |
| `tower_ast_reindex` | Rebuild the whole-project symbol index by enumerating all workspace files and parsing each. Forces a full reindex; use after large external changes or on a cold cache. |
| `tower_ast_replace_symbol_body` | Replace the body span of one uniquely resolved symbol through host-applied workspace edits. |
| `tower_ast_search_symbols` | Search the in-memory cross-file symbol index for symbols matching a given name and optional kind. The index tracks files as they are indexed, changed, or deleted. |
| `tower_create_directory` | Create a directory at the given workspace-relative path (recursive mkdir). |
| `tower_create_file` | Create or overwrite a file at the given path with the provided content. Supply expected_version (hex SHA-256 from a prior tower_read_file with with_version:true) to enable optimistic compare-and-swap: the write is rejected with a precondition error if the file changed since you read it. |
| `tower_delete_file` | Delete a file from the workspace at the given path. |
| `tower_edit_range` | Replace the byte range [start_byte, end_byte) of an existing file with the replacement string, splicing it into the current content and committing atomically. Both start_byte and end_byte must fall on UTF-8 character boundaries. end_byte must be ≤ the file length. start_byte must be ≤ end_byte. An empty replacement deletes the span; start_byte == end_byte inserts without removing. Supply expected_version (hex SHA-256 from a prior tower_read_file with with_version:true) to enable optimistic compare-and-swap. |
| `tower_find_file` | Find files in the workspace whose path matches the query string. |
| `tower_fmt_format` | Enqueue format jobs for one file or the entire workspace. Pass {"path":"<ws-relative>"} to format a single file, or {} to format all indexed files. Returns {"requested":N,"accepted":A,"dropped":D} immediately after enqueuing — does not wait for formatting to complete. |
| `tower_global_replace` | Replace every occurrence of a target string with a replacement string across all indexed files. Supply expected_versions (a JSON object mapping workspace-relative paths to hex SHA-256 hashes) to apply per-file optimistic CAS guards: files whose content has changed appear in the errors array while non-conflicting files still commit. |
| `tower_lint_check` | Run configured linters for one workspace-relative path, or all supported indexed files when path is omitted. |
| `tower_lint_fix` | Apply structured lint fixes for one workspace-relative path, or all supported indexed files when path is omitted. |
| `tower_list_dir` | List indexed files and synthesized directories under a workspace-relative path. |
| `tower_lsp_definition` | Go to the definition of the symbol at the given position in a workspace-relative source file. |
| `tower_lsp_diagnostics` | Run the configured language server over a file's current content and return compiler/linter diagnostics (errors and warnings). Use after editing a file to verify the change did not break it. |
| `tower_lsp_hover` | Return hover information for the symbol at the given position in a workspace-relative source file. |
| `tower_lsp_implementations` | Find implementations for the symbol at the given position in a workspace-relative source file. |
| `tower_lsp_plan_path_rename` | Plan semantic source edits for workspace path moves without applying filesystem mutations. |
| `tower_lsp_plan_safe_delete` | Plan semantic reference cleanup for a declaration without applying workspace mutations. |
| `tower_lsp_references` | Find all references to the symbol at the given position in a workspace-relative source file. |
| `tower_lsp_rename` | Rename the symbol at the given position using the configured language server and workspace apply-edits host capability. |
| `tower_lsp_type_hierarchy` | Find supertypes, subtypes, or both for the symbol at the given position in a workspace-relative source file. |
| `tower_memory_context_for_task` | Search compact task context without unrelated budget fillers. Returns hits, applied_filters, next_cursor, persistence_mode, and durable_data_unavailable; provider retention limits and non-retroactive privacy changes apply. |
| `tower_memory_forget` | Logically delete memory records; deletion is not forensic erasure and external backups/providers may retain data. Returns ordered item outcomes and durability metadata. |
| `tower_memory_get` | Batch-retrieve full records by ID after compact search. Returns ordered item outcomes, persistence_mode, and durable_data_unavailable. |
| `tower_memory_remember` | Store one durable memory record. Returns code, id, revision, persistence_mode, durable_data_unavailable, and durable; durable is true only after durable acknowledgement. Privacy-rule changes are non-retroactive and external backups/providers may retain prior data. |
| `tower_memory_search` | Search compact hits, then use memory_get for batched full-record retrieval. Compact hits omit bodies. Returns hits, next_cursor, persistence_mode, and durable_data_unavailable. |
| `tower_memory_timeline` | Read a bounded half-open memory timeline. Returns compact events, next_cursor, persistence_mode, and durable_data_unavailable. |
| `tower_memory_update` | Update memory records independently. Returns ordered item outcomes plus persistence_mode, durable_data_unavailable, and durable; durable is true only after every successful item is durably acknowledged. |
| `tower_read_file` | Read the raw UTF-8 content of a file at the given workspace-relative path. Pass with_version: true to receive a `version` field (hex SHA-256) alongside `content` for use as an expected_version in a subsequent mutating call (spec 18 optimistic CAS). |
| `tower_reindex` | Force a full re-scan of the workspace: rebuild the file index and text-search index from the current filesystem state (reconciles created and deleted files). Use after external changes or if the index drifted. |
| `tower_rename_path` | Rename a workspace-relative file or directory, optionally planning semantic edits. |
| `tower_safe_delete_symbol` | Safely delete a symbol after planning declaration and reference cleanup. |
| `tower_search_text` | Search all indexed file contents for lines matching the pattern. |
| `tower_semantic_context_for_task` | Collect a bounded semantic context for a task. |
| `tower_semantic_reindex` | Rebuild the semantic index from the host-provided workspace snapshot. |
| `tower_semantic_related_files` | Find files related to a workspace path. |
| `tower_semantic_search` | Search indexed semantic context. |
<!-- tower:mcp:end -->
