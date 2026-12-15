# Start Fabric: Spatial Fabric for Artemis/Sneeze

A small, self-contained example for hosting a spatial fabric to be loaded in [Artemis](https://omb.wiki/en/artemis) or Rubidium. The JSON files, module, and sample models are all included in this repository. An optional editor (Scene Maker) is also included

You will need a (free) GitHub account and be logged in to GitHub to get started.

## Get started

1. [**Fork this repository**](https://github.com/MetaversalCorp/start-fabric/fork) so you have your own copy with all the example files.
2. Open [`01-basic.json`](01-basic.json) to see the basic structure.
3. Open [`02-start.json`](02-start.json) to see a fuller example with more controls, including the camera, lighting, and scene objects.
4. **Get the Fabric URL for Artems:**
   - in your fork, open `01-basic.json` or `02-start.json`,
   - click **Raw**, then copy the **Fabric URL** from your web browser's address bar. It will look like\
     `https://raw.githubusercontent.com/YOUR-GITHUB-ID/start-fabric/main/02-start.json`\
     (replace the username and file name with your own).
   - Use the matching URL for whichever example you want to load.
5. Paste that **Fabric URL** into Artemis or Rubidium to load the example.

The examples refer to `map.wasm` and model files in this repository. Keep those files in place in your fork so the examples can load them. `Resource.sReference` currently has a **127-character limit**, so keep model paths within that length.

More info about spatial fabrics can be found at [omb.wiki](https://omb.wiki/en/guides/fabric-json).

You can edit spatial fabrics by directly editing the included json files (or you can add and edit new json files) using the GitHub text editor. However, a graphics editor (Scene Maker) is included in this repo, that needs the following setup to work.

## Set up the Scene Maker (editing the spatial fabrics)

The Scene Maker is an optional web editor for changing the fabric JSON files visually. It runs on Cloudflare Workers and saves changes back to your fork on GitHub.

1. **Sign up for Cloudflare:** create a free account at [dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up) and verify your email.
2. **Set up the Scene Maker:** follow [editor-setup.md](editor-setup.md) to create a GitHub token, deploy the Worker, and store the token as a secret.
3. **Start editing:** see [using-the-editor.md](using-the-editor.md) for quickstart steps and a sample save.

<img width="1892" height="883" alt="image" src="https://github.com/user-attachments/assets/3d89014a-17c9-4b93-aca8-650baceb9158" />

## Adding your own assets

Upload your own 3D models to the [assets](assets) folder of this repository to have them listed in the Scene Maker.
GLB files are currently supported.

On the assets listing page, click "Add file" then "Upload files" to upload your files.
<img width="1438" height="491" alt="AdobeExpressPhotos_4e38839939bd4043991469dbd9de4625_Edited" src="https://github.com/user-attachments/assets/5dca30ef-9a17-4b3f-82eb-3836e58ed454" />


