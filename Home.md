Welcome to the HQ of maintaining our visible open source projects. Our issues capture the planning process for their landing pages.

Our goal is consistent branding and wording across all of our visible projects. For example, they should all have the same header and footer.

Stay up to date with issue tracking on [waffle.io][].

## Sites

| Docs | :octocat: Repo | Site | npm |
| --- | --- | --- | --- |
| builder | [builder-docs][] | [/open-source/builder][] | [builder-docs](https://www.npmjs.com/package/builder-docs) |
| component-playground | [component-playground-docs][] | [/open-source/component-playground][] | [component-playground-docs](https://www.npmjs.com/package/component-playground-docs) |
| formidable-charts | [formidable-charts-docs][] | [/open-source/formidable-charts][] | [formidable-charts-docs](https://www.npmjs.com/package/formidable-charts-docs) |
| formidable-playbook | [formidable-playbook-docs][] | [/open-source/playbook][] | [formidable-playbook-docs](https://www.npmjs.com/package/formidable-playbook-docs) |
| radium | [radium-docs][] | [/open-source/radium][] | [radium-docs](https://www.npmjs.com/package/radium-docs) |
| spectacle | [spectacle-docs][]| [/open-source/spectacle][] | *[formidable-spectacle-docs](https://www.npmjs.com/package/formidable-spectacle-docs) |
| spectacle-editor | [spectacle-editor-docs][] | [/open-source/spectacle-editor][] | [spectacle-editor-docs](https://www.npmjs.com/package/spectacle-editor-docs) |
| victory | [victory-docs][] | [/open-source/victory][] | [victory-docs](https://www.npmjs.com/package/victory-docs) |

* Name differs between npm package and github repository

[builder-docs]: https://github.com/FormidableLabs/builder-docs
[/open-source/builder]: https://formidable.com/open-source/builder/
[component-playground-docs]: https://github.com/FormidableLabs/component-playground-docs
[/open-source/component-playground]: https://formidable.com/open-source/component-playground/
[formidable-charts-docs]: https://github.com/FormidableLabs/formidable-charts-docs
[/open-source/formidable-charts]: https://formidable.com/open-source/formidable-charts/
[formidable-playbook-docs]: https://github.com/FormidableLabs/formidable-playbook-docs
[/open-source/playbook]: https://formidable.com/open-source/playbook/
[radium-docs]: https://github.com/FormidableLabs/radium-docs
[/open-source/radium]: https://formidable.com/open-source/radium/
[spectacle-docs]: https://github.com/FormidableLabs/spectacle-docs
[/open-source/spectacle]: https://formidable.com/open-source/spectacle/
[spectacle-editor-docs]: https://github.com/FormidableLabs/spectacle-editor-docs
[/open-source/spectacle-editor]: https://formidable.com/open-source/spectacle-editor/
[victory-docs]: https://github.com/FormidableLabs/victory-docs
[/open-source/victory]: https://formidable.com/open-source/victory/

## Problem

Quick terminology: 
- **dox** (**dox site**) 
  
  The documentation site of a specific open-source project: _formidable.com/open-source/victory/ is the victory dox site_ 
- **/docs** 
  
  A folder in the open-source project’s source repository that provides the content for the _dox_. Typically, the `/docs` folder contains `.md` (markdown) files. 
- **lander** 
  
  Only the homepage, or `/index.html`, of a dox site.
- **`*-docs`**
  
  There are two repositories in play: the source code for the open-source project, and the source code for the dox site. If the former is named `project-x`, then the latter will be named `project-x-docs`.

### Requirements
1. The dox site must stay in sync with `/docs` folder (that lives in the GitHub repository’s source).
2. All dox should have the same [content structure][] (with slight modifications between flagship and non-flagship projects). 
3. All dox should have a [consistently branded header and footer][] with Formidable logos in them.  
4. All non-flagship dox should follow the [Formidable brand guidelines][] (fonts, colors, spacey-ness, etc.).

#### Highly Recommended
- All dox should be deployed to formidable.com/open-source/project-x for easiest tracking on Google Analytics.

#### Questionable
- The site must be able to run locally offline. For example, a user should be able to run `npm install project-x` and then run `npm run dox` to see the same dox site that’s live at formidable.com/open-source/project-x.

### Solution 

Aside from the lander, the content for each dox site is generated directly from `/docs` through the use of [`ecology`][], or `markdown-it`, depending on whether component playground is needed or not. The expectation is that the `/docs` will update frequently, whereas the lander will not. 

#### How are the sites deployed?

Each `*-docs` repo has a dependency on the latest `master` of the open source project. 

```.json
"name": "project-x-docs",
"dependencies": {
  "project-x": "FormidableLabs/project-x"
``` 

Before building the dox site, `project-x-docs` pulls down the latest `master`, including any updates to `/docs`, using [`npm update`][].
```.json
"name": "project-x-docs",
"scripts": {
  "update-project": "npm update project-x"
```

Each `*-docs` repo is also hooked up to [Travis][]. After running tests, Travis will build the dox site using the [`build-static`][] command, which you can see in [`builder-docs-archetype`][], or by typing `builder run` in the terminal. Running `build-static` will clean any existing build, update the project, run the static site generator in webpack, and finally copy any static assets that don’t need to be run through webpack.

Travis uses encrypted environment variables to access `formidable.com/open-source` and runs a deploy script (`deploy.sh`), which will secure copy the `/build` folder it created and rename the folder to the appropriate project name.

**Travis will automatically deploy a new version of the dox site on any push to the `master` branch of the `*-docs` repo.**


[`ecology`]: https://github.com/FormidableLabs/ecology
[waffle.io]: https://waffle.io/FormidableLabs/formidable-landers/join
[content structure]: https://github.com/FormidableLabs/formidable-landers/wiki/Content-Components-(Outline)-for-Landers
[`npm update`]: https://docs.npmjs.com/cli/update
[`build-static`]: https://github.com/FormidableLabs/builder-docs-archetype/blob/master/package.json#L15
[Travis]: https://travis-ci.org/profile/FormidableLabs
[`builder-docs-archetype`]: https://github.com/FormidableLabs/builder-docs-archetype
[consistently branded header and footer]: https://github.com/FormidableLabs/formidable-landers/tree/master/src/components
[Formidable brand guidelines]: https://github.com/FormidableLabs/brand/blob/master/Formidable_BrandGuidelinesX.pdf