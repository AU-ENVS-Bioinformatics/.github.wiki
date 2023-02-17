We'll use [Zenodo](https://about.zenodo.org/) (a data archiving tool). 

## Before issuing DOI
- [ ] Make sure the repository is [public](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility).
- [ ] Make sure to include a [license](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)

## Integration with Zenodo

1. Navigate to [Zenodo](http://zenodo.org/).
2. In the upper-left corner of the screen, click Log in -> Log in with GitHub.
3. Navigate to the [Zenodo GitHub page](https://zenodo.org/account/settings/github/).
4. To the right of the name of the repository you want to archive, toggle the button from Off to On to enable it for archiving.

## Creating a release and changelog

If you're some github-actions[bot] for managing releases, please make sure to merge the PR before. 

1. Edit (if using a bot) or create a CHANGELOG.md You may want to follow these [guidelines](https://keepachangelog.com/en/1.0.0/).
2. To the right of the list of files on the main page of the repository, click Releases. 
3. Click Draft a new release
4. Click Choose a tag and type a number for your release following [semantic versioning](http://semver.org/)
5. Add a release title and description. Make sure to mention everyone who contributed to the project (so she will be included in the contributor's section). 
6. Publish the release (you can always edit it later). 

## Obtaining DOI (and, most important, DOI badge)

Automatically in [Zenodo GitHub page](https://zenodo.org/account/settings/github/) you should see how a new DOI has been created for this version. There is already a unique identifier for the repository.

You can obtain the DOI badge by clicking on the badge which appears under the repository name. Most of the time, what you want is to copy it as Markdown and paste it into your README.md file just under the title. 
