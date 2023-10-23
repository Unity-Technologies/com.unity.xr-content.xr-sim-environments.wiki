# Supported package versions

| Branch | AR Foundation version |
| :---   | :--- |
| main   | 6.0 |
| 1.0/release | 5.1 |

# How to modify and release this package

1. Open the `Project` directory in Unity.

2. If you are making changes related to unreleased changes in AR Foundation, add AR Foundation to the project [from disk](https://docs.unity3d.com/Manual/upm-ui-local.html).

3. Make your desired changes in the `Assets/UnityXRContent` directory.

4. Right click the `UnityXRContent` directory in the Project view, and select **Export Package**.

5. Overwrite the existing .unitypackage file in `com.unity.xr-content.xr-sim-environments/UnityPackage~`.

6. Open `com.unity.xr-content.xr-sim-environments/package.json` and bump the version number.

7. Make a pull request containing all these changes.

    - Required reviewer: @cjwills
    - Do not proceed until this pull request is merged.

8. Create a new tag.

    - `git tag <new version number>`, e.g. `git tag 2.0.0-pre.2`
    - `git push origin <new version number>`

    ℹ️ Creating a new tag at the origin will trigger a Yamato job to **Pack** a signed tarball of the package.

9. Go to [XR Sim Environments on Yamato](https://unity-ci.cds.internal.unity3d.com/project/2001/jobDefinition/.yamato%2Fpackage-pack.yml?nav=jobDefinitions).

10. Click on the Job ID of your Pack job to access the artifacts.

11. Download and unzip the **packages** artifact. There should be a tarball in there.

12. Go to [Releases](https://github.com/Unity-Technologies/com.unity.xr-content.xr-sim-environments/releases) of this repo and click **Draft a new Release**.

13. Fill out and submit the release form.

    - In the **Choose a tag** dropdown, select the tag you made in step 7.
    - Drag the tarball from step 10 to the **Attach binaries by dropping them here** box.
    - If this is a pre-release, uncheck **Set as the latest release** and check **Set as a pre-release**.
    - If you are not releasing from `main`, uncheck **Set as the latest release**.
    - Click **Publish Release**.

14. Make a pull request to AR Foundation to update the release version used by XR Simulation. ([Example PR](https://github.cds.internal.unity3d.com/unity/arfoundation/pull/1169))

