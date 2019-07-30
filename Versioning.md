Ember uses a form of the Semantic Versioning 2 system for version numbers. https://semver.org/

## X.Y.Z-V.W

### X.Y.Z

Where X, Y, and Z are non-negative integers and have no leading zeros. X, Y, and Z must be present in all versions.

1. Z is incremented when a backwards-compatible bug fix is implemented.
2. Y is incremented when a backwards-compatible feature is added.
3. X is incremented when backwards-incompatible code is introduced.

### -V.W

This segment is never given it's own release and is only referenced in commits of the code.

1. V must have a value of either "a" or "b" signifying "alpha" and "beta" respectively.
- Use "a" in versions in the "development" branch.
- Use "b" in versions in the "release" branch.
- See "Git Flow" for branch documentation
2. W is an non-negative integer that represents the commit number of the alpha or beta build.

## Example Version Flow
For the purposes of this example, we'll say that the most recent public release is 1.2.3. We are developing a new backwards-compatible feature for Ember. 

On the "development" branch, the code will have the version 1.3.0-a.1. This means that this is the first commit of the alpha build of version 1.3.0. As we push more commits to the development branch, the last value "W" increments.

When all functionality has been added to the development version and it is ready for release, it will be forked off into a "release" branch and given the version 1.3.0-b.1. This means that this is the first commit of the beta build of version 1.3.0. The value in place of "W" (1 in this case) will increment with every commit made to the release branch. These commits are usually aimed at fixing bugs in the code before it is released.

When all functionality is implemented and all known bugs have been fixed, the branch should be merged into "master" where it will be given the final version number: 1.3.0. The -v-w has been left off since this is no longer a pre-release build. 

When a new version is finalized in the "master" branch and has the proper versioning in the code's header, a formal release should be made on GitHub so the release will be easy to find in the future from the releases tab.
