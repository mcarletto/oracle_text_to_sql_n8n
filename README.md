# Oracle Text-to-SQL — n8n workflow portfolio

This public portfolio contains three sanitized n8n workflow exports demonstrating an Oracle metadata and Text-to-SQL pipeline.

## Workflows

| File | Purpose |
|---|---|
| 01-oracle-relational-scope.json | Reads metadata for selected Oracle tables, profiles a limited sample, and uses an AI call to draft table and column descriptions. |
| 02-text-to-sql-drive-gpt.json | Reads a business specification, data dictionary, and relational scope from Google Drive; asks GPT to generate structured Oracle SELECT queries; saves the result to Drive. |
| 03-oracle-catalog-and-scope.json | Demonstrates Oracle inventory, selected-table documentation, and relational-scope steps. |

The Text-to-SQL workflow generates SQL for review. It does not execute the generated SQL against Oracle.

## Import and configure

1. In n8n, choose Workflow → Import from File and select a JSON file.
2. Reconnect credentials in n8n: Oracle, Google Drive, OpenAI Chat Model, and HTTP Bearer Auth as applicable.
3. In the Drive workflow, select the source documents and destination folder after import.
4. Replace SEU_SCHEMA, EXEMPLO_TABELA_1, EXEMPLO_TABELA_2, and the fictitious minimundo with approved values.
5. Use a read-only Oracle account. The metadata-documentation flow samples rows and sends evidence to an AI provider; do not use sensitive tables for a public demo.

The exports are inactive, contain no pinned execution data, and have credential references and Drive file/folder identifiers removed. Placeholder inputs must be configured before execution.

## Portfolio / resumo

These sanitized workflow files are shared for portfolio review. They omit live credentials, private Drive references, real minimundo text, and environment-specific schema/table selections.

Os fluxos demonstram inventário de metadados Oracle, escopo relacional, documentação assistida por IA e geração de consultas SQL Oracle. As versões publicadas usam placeholders e precisam de credenciais e arquivos autorizados para execução.
