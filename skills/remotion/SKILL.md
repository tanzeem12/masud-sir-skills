---
name: remotion
description: Make videos with code using Remotion (React). Use when user says "Remotion diye video banao" or for programmatic video, lessons, motion graphics rendering.
---

# Remotion

## Create a project

- Check that Node 16 or newer is installed before creating a project.

- Create a Hello World project with `npx create-video@latest --yes --hello-world remotion-video`.

- Create a blank project with `npx create-video@latest --yes --blank my-video` when the user wants an empty start.

- Move into the new folder with `cd remotion-video` before any other command.

## Preview and edit

- Start Remotion Studio with `npm run dev` from the project folder.

- Edit the React components in `src` to change text, timing, animation and layout.

- Keep each video as a composition with a clear id, width, height, frame rate and duration.

## Render a video

- List the compositions first when the render command needs an id.

- Render one composition with `npx remotion render HelloWorld out/HelloWorld.mp4`.

- Expect the first render to download Chrome Headless Shell before it starts.

- Check that the output file exists in `out` and report its size.

## Verify the install

- Treat a missing composition id as a prompt to pass the id explicitly.

- Treat a git commit failure during creation as non fatal when the project folder is complete.

- Read the license page before using Remotion for a company of more than three people.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Remotion on GitHub](https://github.com/remotion-dev/remotion) for the source and README.

- [Remotion docs](https://www.remotion.dev/docs) for creating projects, compositions and rendering.

## Alternatives for better results

- Offer the Hello World template for a first test and the blank template for a custom video.

- Offer a vertical template such as TikTok when the user wants a short phone video.

- Offer server side rendering when the user wants many videos from data.
