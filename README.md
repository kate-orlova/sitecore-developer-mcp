# Prompt and Skill library for Sitecore Developer MCP
A collection of practical prompts, skills, examples and use cases for working with SitecoreAI through the Sitecore Developer MCP server.

## Overview
This repository contains an evolving collection of prompts demonstrating how the Sitecore Developer MCP server can be used to interact with SitecoreAI and support component development and content modelling workflows.

## Getting Started

### Prerequisites
The Developer MCP server communicates over Streamable HTTP and MCP OAuth. The production server URL is [https://edge-platform.sitecorecloud.io/mcp/developer](https://edge-platform.sitecorecloud.io/mcp/developer) and the server name is `sc-developer`.

You can connect your preferred AI client to the Developer MCP server. To set up the connection in Claude Code follow these steps:
1. Run the below command:
```
claude mcp add --transport http sc-developer https://edge-platform.sitecorecloud.io/mcp/developer
```
1. When Claude Code opens a browser window, sign in to your SitecoreAI instance to complete authentication.

## Prompt Library
The prompts are organised into functional categories to make it easier to discover and explore different use cases:

1. [Component Management](https://github.com/kate-orlova/sitecore-developer-mcp/tree/main/prompts/component%20management) for discovering existing components within a SitecoreAI instance, retrieving component details, and creating and updating components.