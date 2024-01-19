1. Checkout `master`: `git checkout master && git pull`
1. Evaluate a new version by incrementing a major, minor or micro number. Typically increment micro only if there are bug fixes. New features need to increment at least minor version.
1. Create a branch: `git checkout -b v1.1.0`
1. Edit these files:

   * `rtree/__init__.py` with new version
   * `CHANGES.rst` with guidance from https://github.com/Toblerity/rtree/compare/1.1.0...master
   * Optional: CREDITS.txt or pyproject.toml
1. Commit with message "Release 1.1.0" and `git push <your-branch> v1.1.0`
1. Create a pull request with an optional message
1. Ensure all tests pass. Check the rendered docs from readthedocs.org and make sure the release notes look OK. If all is goo, click "Squash and merge"
