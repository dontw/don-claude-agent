# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Claude Code agents repository that contains custom agent definitions for specialized tasks. Agents are defined in markdown files with YAML frontmatter that specify their behavior, model, and configuration.

## Repository Structure

- `*.md` files: Agent definition files with YAML frontmatter containing agent configuration and system prompts
- Each agent file defines:
  - `name`: Agent identifier
  - `description`: When and how to use the agent (including examples)
  - `model`: Which Claude model to use (e.g., "sonnet")
  - `color`: UI color for the agent
  - System prompt defining the agent's role and capabilities

## Current Agents

- **security-code-reviewer**: Specialized agent for reviewing code changes for security vulnerabilities, critical bugs, and architectural flaws. Focuses on authentication, input validation, API security, data exposure risks, and financial transaction security.

## Agent Development

When creating or modifying agent definitions:

1. Use proper YAML frontmatter format with required fields (name, description, model, color)
2. Include clear examples in the description showing when to use the agent
3. Write comprehensive system prompts that define the agent's expertise and methodology
4. Follow the security-focused approach established in existing agents
5. Ensure agent descriptions provide clear triggers for when Claude Code should invoke them

## Security Focus

This repository emphasizes defensive security practices. Agents should:
- Focus on identifying vulnerabilities and security flaws
- Provide structured output with severity levels
- Include specific remediation guidance
- Prioritize issues that could lead to data breaches, financial loss, or system compromise