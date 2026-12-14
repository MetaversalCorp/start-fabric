**Before you start, fork the [MetaversalCorp/start-fabric](https://github.com/MetaversalCorp/start-fabric) repository to your own GitHub account.** Every step below uses your fork, so replace `<your-github-id>` with your GitHub username.

Two sites are involved. GitHub issues the token, and Cloudflare stores it for the Worker. The Worker code that sends the JSON to GitHub still has to be in the repo; these steps only give that code permission to commit.

## GITHUB
**On [github.com](http://github.com), create the token**

1. Open [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new). The same page is your profile picture, then **Settings**, **Developer settings**, **Personal access tokens**, **Fine-grained tokens**, **Generate new token**.

2. Name it, and set an expiration.

3. Set **Resource owner** to `<your-github-id>`, your own GitHub account.

4. Set **Repository access** to **Only select repositories**, and choose `start-fabric`.

5. Under **Permissions**, set **Contents** to **Read and write**. Leave the other permissions unset.

6. Click **Generate token** and copy the value. **GitHub shows it only once**. This is the `GITHUB_TOKEN`

## CLOUDFLARE
**On [dash.cloudflare.com](http://dash.cloudflare.com), connect the repo and store the token**

1. Sign in at [https://dash.cloudflare.com](https://dash.cloudflare.com).\
Using SSO (e.g. Google, Apple) produces the smoothest workflow.

2. Go to **Workers & Pages**, then **Create application**
<img width="1382" height="270" alt="AdobeExpressPhotos_b79559a86b244948b91982a092622b34_Edited" src="https://github.com/user-attachments/assets/68d30245-4471-44d7-9470-7949071aa0ba" />

<hr>

And import the `your-github-id/start-fabric` fork. \
<img width="50%" height="50%" alt="AdobeExpressPhotos_c4915128e25340ecb24a26b10fbdebd9_Edited" src="https://github.com/user-attachments/assets/10320c1a-78bf-49b2-ac7e-3b60766e825f" />


GitHub will ask you to install and authorize the **Cloudflare Workers & Pages** app on your account. Limit it to this repository.

3. On the **Set up your application** dialog, you can enter any **Project Name** (e.g. scenemaker)

Leave the build command empty, keep the deploy command as `npx wrangler deploy`, and deploy once so the Worker exists.

4. Open that Worker, then **Settings**, then **Runtime variables and Secrets**. Add these runtime 3 variables:
   - `GITHUB_REPO`: `<your-github-id>/start-fabric`
   - `GITHUB_BRANCH`: `main` (or the branch you want the editor to read and save)
     
   - `GITHUB_TOKEN` : Add a secret (enable Secret checkbox) named `GITHUB_TOKEN` and paste the token.
   <img width="50%" height="50%" alt="AdobeExpressPhotos_622014eb03ef488088033830ebdae0f1_Edited" src="https://github.com/user-attachments/assets/6c93dd97-a103-489b-a1a6-5b74361b9c97" />

<details>
<summary>More details about the Cloudflare mechanism</summary>
The Worker uses these values to read and save files in your fork. Keep them as runtime variables here rather than putting a specific account or branch in `wrangler.jsonc`; that lets the same config work for the original repository and forks. The config's `keep_vars` setting preserves these dashboard variables on later deployments. (The token under **Settings**, then **Build** is Cloudflare's own deploy credential, and the Worker cannot use it to commit.)

After the variables and secret are saved, a save from the web app can commit the JSON to the configured branch. That commit triggers the same Cloudflare deploy as a normal push. When the expiration date arrives, repeat the GitHub step and replace the secret.
</details>

The Scene Maker editor should now be live at:
### `https://<project-name>.<your-github-id>.workers.dev/editor/`

Once setup is done, see [using-the-editor.md](using-the-editor.md) to start editing.
