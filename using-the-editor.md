# Using the Scene Maker editor

Quickstart for editing a fabric in the Scene Maker. Set it up first with [editor-setup.md](editor-setup.md).


<img width="1918" height="1028" alt="image" src="https://github.com/user-attachments/assets/1bdf0944-c979-4da3-91ff-516ebe763d10" />


## Quickstart

1. **Open the editor.** Go to the Scene Maker editor URL (for example `https://<project-name>.<your-github-id>.workers.dev/editor/`).
2. **Pick a file.** Choose a fabric JSON file such as `02-start.json` from the file list and click **Load**.
3. **Select an object.** Click it in the 3D view or in the scene tree. Its values appear in the **JSON** and **Properties** panels.
4. **Edit the scene**
    1. Use **Move**, **Rotate**, or **Scale** to manipulate the selected object in the view, or
    2. Edit values in the **JSON** or **Properties** panels. 
    3. **Snap** controls grid snapping.
    4. **Undo** and **Redo** step through changes.
5. **Save the changes**
   1. Click **Save** to overwrite the loaded file, or
   2. **Save As...** to write a new file.

## Sample save

1. Load `02-start.json`.
2. Select an object and use **Move** to drag it somewhere new.
3. Click **Save As...** and enter `03-my-edit.json` (or click **Save** to overwrite the current file).
4. The editor commits the JSON to your repository through the Worker. Check the repository's commit history to confirm the new commit.

## Wait up to 5 minutes for changes to show up

After a save, the file is committed to GitHub right away, but the **raw URL** (`https://raw.githubusercontent.com/YOUR-USERNAME/start-fabric/BRANCH/FILE.json`) used by the Sneeze Browser is cached. **It can take up to 5 minutes for your changes to be picked up.** If you reload the fabric and still see the old version, wait a few minutes and try again.
