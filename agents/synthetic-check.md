# Agent design · arithmetic reviewer

> [!IMPORTANT]
> **Do not upload personal data or official information.** Use only fictional examples. This includes prompts, agents, code, notebooks, screenshots, logs and attachments. Do not share such data with AI services or in issues, pull requests or comments.
>
> **Keine personenbezogenen oder dienstlichen Daten hochladen.** Verwenden Sie ausschließlich erfundene Beispiele. Das gilt auch für Prompts, Agenten, Code, Notebooks, Screenshots, Protokolle und Anhänge. Geben Sie personenbezogene oder dienstliche Daten weder an KI-Dienste weiter noch auf GitHub ein.

This is an illustrative specification for local review. It is not an installed agent.

- Input is fixed to the fictional values 120, 80 and 50 and a proposed total of 260.
- Reject any other input. Do not request context or attachments.
- No network, tools, file access, retrieval, memory or external model calls.
- Recalculate the total and return the difference from the proposed total.

Expected result: the sum is 250. The proposed total exceeds it by 10.
