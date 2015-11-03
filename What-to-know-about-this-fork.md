## [Branches](https://github.com/rugk/threema-msgapi-sdk-php/branches)

[`community`](https://github.com/rugk/threema-msgapi-sdk-php/tree/community) is a branch for development on the repo. It should always be kept up-to-date like `official`, but here you can change and tweak things.
This is the default branch and all Pull Requests go to this one.

[`official`](https://github.com/rugk/threema-msgapi-sdk-php/tree/official) should always be kept up-to-date with the [downloadable version](https://gateway.threema.ch/en/developer/sdk-php) from the homepage.
Except this no things should be modified their.

[`latestgithub`](https://github.com/rugk/threema-msgapi-sdk-php/tree/latestgithub) is protected and should (and cannot) be changed. It shows the state before Threema [added the notice to their repo](https://github.com/threema-ch/threema-msgapi-sdk-php/commit/1452fdf8dc4774a38593519522a19db3ff54f3d0) that it is not be maintained anymore.

## [Releases](https://github.com/rugk/threema-msgapi-sdk-php/releases)

Of `latestgithub` only [one release](https://github.com/rugk/threema-msgapi-sdk-php/releases/tag/v1.1.2%40github) was created. As the branch is not updated this will be the only release.

When updating `official` with a new version from the website a release should be published. It should be named with the version number listed on the website.

If `community` goes into a publishable state where enough changes compared to `official` are done and it is intended to publish it it may also be released there. In this case the version number should be independent of the version it is forked of, but it should mention the original Threema SDK version (e.g. `v0.1 (based on v1.1.2 of the original Threema SDK`).