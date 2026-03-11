Here is the docsify release process.

## Steps

1. Create a release PR. [New pull request](https://github.com/docsifyjs/docsify/compare/master...develop)

> [!NOTE]
> You can write the Changelog manually, such as [#1524](https://github.com/docsifyjs/docsify/pull/1524)  
> Waiting for a review from [@docsifyjs/reviewers](https://github.com/orgs/docsifyjs/teams/reviewers)

2. Pull the latest changes

> [!NOTE]
> Your local `develop` and `main` branches should be up to date with the remote.

```bash
git clone git@github.com:docsifyjs/docsify.git
```

3. Check whether you have npm access or not

> [!NOTE]
> If not, please contact [@docsifyjs/reviewers](https://github.com/orgs/docsifyjs/teams/reviewers)

4. Checkout the develop branch

> [!NOTE]
> The current default branch is `develop`, you can skip this step.

5. Install dependencies

```bash
npm i 
```

6. Run all tests

```bash
npm test
```

7. Make sure the lib, theme folder and others are created and verify the numbers of files present in the lib theme and src

8. Run publish script

> [!IMPORTANT]
> You should ensure you are logged into npmjs. You can check this by running `npm whoami`.

```bash
npm run pub
```

- it will ask for the version, give the version. such as: `4.12.0`
- It will do the release. F.e. [ed4b5be6](https://github.com/docsifyjs/docsify/commit/ed4b5be698d84967532b4667b832b33fdf488d8a)
- It will also push the changes to the develop branch (verify this)

![](https://cdn.jsdelivr.net/gh/sy-records/staticfile/images/docsify/release.png)

> [!NOTE]
> The changelog may need to be updated. If there are changes, remember to describe them. F.e. [a2132c89](https://github.com/docsifyjs/docsify/commit/a2132c89eabc0d93c9501479d430ce44205b0b47)

> [!NOTE]
> Do ***not*** update snapshots during this time. Snapshot updates must be reviewed and approved via the regular pull request process to ensure we're not snapshotting bugs.

9. Checkout the `main` branch

```bash
git checkout main
```

10. Pull the changes from remote develop

```bash
git merge develop
```

11. Push the changes to `main`

```bash
git push
```

12. Release the version tag to GitHub

Go to [https://github.com/docsifyjs/docsify/releases](https://github.com/docsifyjs/docsify/releases)

## Verify

1. Check the version of both docsify ~and docsify-server-renderer~ in npm

- [docsify](https://www.npmjs.com/package/docsify)
~- [docsify-server-renderer](https://www.npmjs.com/package/docsify-server-renderer)~

2. Compare the `develop` and `main` branches in our github

> [!NOTE]
> there should not be any differences in commits; both should be same.

3. Check the changelogs in both branches

4. The release PR ([4.12.0](https://github.com/docsifyjs/docsify/pull/1493)) should be merged/closed automatically by now

> [!NOTE]
> if not then there is some problem.