# WebCAD

Design mechanical parts and simple mechanisms from a conversation. WebCAD is a CAD app that runs in the browser. With this plugin, your assistant writes the model in ArchScript, WebCAD's text modelling language, builds it in WebCAD, shows you pictures of it and gives you a STEP file that opens in other CAD tools or can go to a machine shop or a 3D-print service.

## What it adds

- **The WebCAD connector** (`https://mcp.webcad.ca/mcp`): tools to look up ArchScript, check a script, build it, capture pictures of it and export a STEP or STL file.
- **The `build-parts` skill**: the order in which to use those tools (look up, write, check, build, fix, show, deliver) and when a design counts as done.

## Use it

1. Install the plugin, then connect WebCAD from the plugin's Connectors tab and sign in with your WebCAD account (sign up at [app.webcad.ca](https://app.webcad.ca)).
2. Ask for a part, for example: "Design a 100 x 60 x 6 mm mounting plate with four M5 holes 8 mm from the edges and give me a STEP file."

Every build reports PASS, or FAIL with the problems found, so the assistant fixes them before it calls a part done. A PASS means the model builds in WebCAD; whether a part is right for its purpose (fit, strength, safety, manufacturability) still needs a person's review.

## Data

The plugin itself runs nothing on your computer and stores nothing. When you use it, your assistant sends the ArchScript it writes and the picture and file requests to WebCAD's server at `mcp.webcad.ca`, signed in as your WebCAD account. WebCAD builds the model and returns the result, pictures and STEP download links. Looking things up, checking scripts, building and pictures use no WebCAD credits; a STEP file uses 1 and each stress or thermal study a build runs uses 2, from your WebCAD account's credits. WebCAD does not keep your scripts after a build. Where the app shows WebCAD's 3D view, the shape of each part you build is kept for 24 hours for that view. STEP files are deleted after 7 days, and their download links expire after 24 hours. Details: [app.webcad.ca/mcp](https://app.webcad.ca/mcp) and the [privacy policy](https://app.webcad.ca/privacy.html).

## Support

[app.webcad.ca/mcp#support](https://app.webcad.ca/mcp#support) or info@webcad.ca.
