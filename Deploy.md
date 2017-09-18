# How to deploy

0. Make sure the dependency on the open source project (e.g. `project-x`) is pinned to a specific version (instead of `"project-x": "*"`, which it may have been previously). 

1. Make sure the static build is working correctly by testing it locally:
    ```sh
    builder run build-static # Builds site to static HTML/JS in `/build`
  
    builder concurrent server-static open-static # Open the static build in your browser
    ```

2. Update the version of the docs site (e.g. `project-x-docs`) and publish it to npm.

    Versioning Notes

    For a reliable systems of releases, the docs site should aim for versioning along these lines:

    - **Patch**: Typos, missing assets, broken styles, very minor copyedits.
    - **Minor**: Add a new page, change styles.
    - **Major**: Rearchitect how the lander works, remove pages, or something else huge.

3. Create a new pull request in [formidable.com-aws](github.com/FormidableLabs/formidable.com-aws) pointing to the new version of the docs site (e.g. `project-x-docs`) in the dependencies and then [just read the instructions!](https://github.com/FormidableLabs/formidable.com-aws#formidablecom---aws)