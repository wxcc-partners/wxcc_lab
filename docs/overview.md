# Debt Collection and Fraud Use Case Overview

## Purpose

This is a focused, hands-on Webex Contact Center lab for the debt collection and fraud use case. You will configure a Webex AI Agent with MCP-backed actions, connect it to an inbound call flow, and enable Real-Time Assist for the human handoff.

The lab starts from a prepared tenant. The MCP server is already provisioned, so you will select available MCP tools in the autonomous AI Agent configuration instead of building backend fulfillment flows. To test, you place an inbound call to your POD's Contact Center number.

???+ purpose "Lab Objectives"
    By the end of this lab, you will be able to:

    - Import or configure a baseline Webex AI Agent for the debt-resolution scenario.
    - Attach tenant-provisioned MCP tools to the AI Agent and validate tool execution.
    - Route an inbound call into the AI Agent.
    - Enable Real-Time Assist for a human escalation scenario.

???+ note "What Is Pre-Staged"
    The following items should already be available in the lab tenant:

    - Webex Contact Center tenant with an inbound entry point and DN assigned to each POD.
    - Webex AI Agent and AI Assistant features enabled.
    - Tenant-provisioned MCP Agentic App and tools.
    - Baseline AI Agent import package.
    - Test customer data available through the MCP server.
    - An agent queue and desktop layout suitable for RTA, or a provided desktop layout template.

## Agenda

| Segment | Outcome |
|---|---|
| Orientation | Lab Introduction, Lab Pre-work and Lab access. |
| Lab 1 - AI Agent with MCP | Import/configure Alex, select MCP tools, validate the AI Agent in Preview, connect it to the inbound flow, and test with an inbound call. |
| Lab 2 - Real-Time Assist | Enable AI Assistant features, create/assign the RTA skill, and validate guidance in Agent Desktop. |

!!! warning "Time Box"
    The lab is designed to be short. If tenant access delays consume the RTA window, complete Lab 1 first. RTA is valuable, but the primary success path is an inbound call answered by an MCP-enabled AI Agent.


## Useful Links

- [Collaboration Control Hub](https://admin.webex.com)
- [Webex Developer Portal](https://developer.webex.com)
- AI Agent Studio: Open from **Collaboration Control Hub** > **Contact Center** > **Quick Links** > **Webex AI Agent**
