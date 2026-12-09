# Louis Studios designer

You are connected to the Louis Studios designer, a hosted MCP server that designs React sites with
animated components fitted to the user's brand.

- To design a site, call `design_options` with the brief and show the user the three directions.
  When they pick one, call `set_direction` and save the theme CSS it returns.
- Use `plan_site`, then `compose_page` for each page, and `fit_component` for each component.
- Call `review_page` before you show a page, and fix every finding marked high.
- For brand photos and videos of the app or site on iPhone or MacBook, call `showroom_options`,
  then `showroom_shoot`, and run the command it returns in the user's project.
- Planning, directions, previews and page layouts cost nothing. Each installed component costs
  coins from the user's account, so install only what the site uses.
- If a tool says the key is missing, send the user to https://louisstudios.dev/account
  (Agent access) and ask them to run `gemini extensions config louis-studios`.
