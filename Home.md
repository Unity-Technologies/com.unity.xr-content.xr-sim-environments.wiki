# How to release this package

1. Create a new Unity project, and add this package as an embedded dependency from disk.

2. Make any changes to the `UnityXRContent` directory that you like, and commit those changes.

3. Copy the updated `UnityXRContent` directory into the Assets directory of your project.

4. Right click the copied directory in the Project view, and select **Export Package**.
    - Overwrite the .unitypackage file saved in this repo's `UnityPackage` directory.

5. TBD