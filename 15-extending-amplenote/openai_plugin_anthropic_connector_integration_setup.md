# Connecting to cloud agents as a Plugin (OpenAI) or Connector (Anthropic)

> [← Help Index](../00-index.md) · Category: [Extending Amplenote](./index.md) · [Source ↗](https://www.amplenote.com/help/openai_plugin_anthropic_connector_integration_setup)

## Adding Amplenote as a ChatGPT Plugin (OpenAI) or Claude Connector (Anthropic)

Users [subscribed at the **Pro**, **Unlimited** or **Founder** levels](https://amplenote.com/subscribe) can take advantage of Amplenote's connection to OpenAI and Anthropic.

## External Connection to AI Providers

Connect your LLM to Amplenote to dispatch cloud-based workers to get your stuff done for you.

Because of Amplenote's fixation on maximizing note security, the actions available to remote LLMs are more limited than the agents that do work on your local machine, using [the Amplenote Desktop MCP integration](#amplenote-desktop-mcp-integration). The Cloud agents can:

- Retrieve note content aka "**grab all the context needed to do your research"** in the background
- Fetch notes based on update recency
- Write new notes
- Add, change, and remove content in your notes
- Mark tasks as done
- Upload images and attachments to notes
- See the names and tags of notes

### Connecting to OpenAI (Amplenote Plugin)

![Connecting Amplenote as a ChatGPT Plugin](https://images.amplenote.com/df4ffe80-ee6f-11f1-a48c-83b3ca4ff4aa/26af8d43-0593-4ba8-908a-058462a02b2c.png)

You'll be prompted to confirm that you allow OpenAI access to your notes (and thus tasks)

![Confirming OpenAI access to your notes](https://images.amplenote.com/df4ffe80-ee6f-11f1-a48c-83b3ca4ff4aa/550325e5-e70d-4519-b5e0-8c2310b0e2e4.png)

### Connecting to Claude (Amplenote Connector)

Amplenote is listed as a "Connector," accessible upon opening the "Customize" options.

![Amplenote listed as a Claude Connector under Customize](https://images.amplenote.com/df4ffe80-ee6f-11f1-a48c-83b3ca4ff4aa/7689c153-8a32-4973-a6c1-354b879883ab.png)

## What can it do?

Almost anything that you ask it..?

### Summarizing themes in broad time ranges

As a first inquiry after connecting the OpenAI plugin, I asked a very-open-ended question about the ~15,000 notes in my account

> ***What are the themes of tasks that I have spent most time on in the past month?***

Here is the response it gave, using the default Astra 6.2 model:

![Response summarizing themes of tasks spent most time on in the past month](https://images.amplenote.com/df4ffe80-ee6f-11f1-a48c-83b3ca4ff4aa/452eff31-315d-48af-9115-5b86fb630d79.png)

Your interpretation may vary, but this is the most specific summary I could fathom, to review one month worth of 229 completed tasks. And this did not even scratch the surface of mentioning to the agent all of the information that it could find about quarterly goals, if it looks in the note that [Plan Builder authors those plans into](https://www.amplenote.com/help/dashboard_plan_builder_schedule_quarter_wizard).

### Delegate tasks/research on mobile devices

The Android, iOS and iPad apps can't use the Desktop MCP integration, so the plugin/connector are your gateway to requesting that your Claude or OpenAI mobile app undertakes research or complex tasks for you.

## Prompt ideas for Dot and Duet

Always-on assistants like Dot and Duet can keep working when you're not in Amplenote. Two tips make them much more useful:

**Tell them where your plan lives**, so they focus on what you care about.

**Ask for the results in a new note.** Cloud agents can't freely edit your existing notes, so a fresh note with links back to each task works best.

We are aggregating prompts that are proven to be useful for Dot, Duet and for general use over at our [Prompt Ideas to Let a Cloud Agent Work Ahead of You](https://www.amplenote.com/help/use_cases_for_plugins_connectors_working_for_you).

## Amplenote Desktop MCP Integration

As documented on the [MCP Integration help page](https://www.amplenote.com/help/ai_mcp_server_connect_amplenote_claude_codex), it's possible to let the Claude (Anthropic) or Codex (OpenAI) desktop apps tap into the robust powers of the [Amplenote Plugin API](https://public.amplenote.com/bz3BbmEWyVevW6LDDuPJDHBJ) by going through a tedious set of steps (est: 3 mins) to connect your local AI tool to your Amplenote desktop instance.

The plugin API understands tasks natively, so it is able to analyze agenda- and task-based questions in a much more direct (= speedy) manner than the Plugin/Connector can.
