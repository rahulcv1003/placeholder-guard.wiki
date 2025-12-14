Placeholder Guard – Project Wiki
Overview

Placeholder Guard is a lightweight Chrome extension designed to prevent accidentally sending emails or messages that still contain placeholders or unfinished user-action prompts such as “insert phone number”, “update link”, or “replace details”.

This problem commonly occurs when using AI-generated drafts, templates, or quick copy-paste workflows.

Problem Statement

AI tools and templates are excellent at drafting content, but they often leave behind instructions or placeholders that require manual updates.
In fast-paced workflows, these are easy to overlook , leading to incomplete or unprofessional messages being sent.

This project aims to eliminate that risk.

Thought Process

The problem is deterministic, not probabilistic
If a phrase clearly indicates user action, it can be detected without AI.

Most communication happens in the browser
Gmail, Zoho Mail, WhatsApp Web, and similar tools are web-based.

The solution should intervene only when necessary
No constant popups, no heavy background processing.

Solution Approach

Use a rule-based detection engine:

Common placeholder phrases

Instructional wording

Template markers and patterns

Perform local text scanning using string matching and regex

Trigger checks:

Automatically before sending a message

Non-intrusively while typing (debounced)

Key Design Principles

No Machine Learning

No external APIs

Privacy-first (local only)

Performance-optimized

Browser-native

Supported Contexts

Gmail Web

Zoho Mail Web

WhatsApp Web

Any web-based text input, textarea, or contenteditable editor

What It Does

Detects placeholder and action-required phrases

Warns users before sending unfinished messages

Allows intentional override when needed

What It Does Not Do

Does not modify or rewrite content

Does not store or transmit user data

Does not rely on AI inference

Guiding Principle

If a message still requires human action, it should not be sent silently.

Placeholder Guard exists as a small but effective safety net for modern, AI-assisted workflows.