# Release preparation

This release pairs Lango Server **0.2.4** with Lango Boss **0.1.0**. Boss's manifest and lockfile require Server `^0.2.4`; the lock integrity is tied to the exact staged Server archive. Version 0.2.3 on the registry lacks required execution/database APIs and `Builder.loadDeployment()`.

The commands below prepare and test artifacts. They do not publish automatically.

## 1. Prepare Server

From the sibling Server checkout, install development dependencies and run its checks:

```sh
cd ../lango-server
npm ci --ignore-scripts
npm test
mkdir -p ../lango-boss/.test-output/release
npm pack --ignore-scripts --json --pack-destination ../lango-boss/.test-output/release
```

The archive is `lango-project-lango-server-0.2.4.tgz`. Build before packing with `--ignore-scripts`; Server's `npm test` starts with its normal build.

## 2. Stage Server in Boss

```sh
cd ../lango-boss
npm run stage:server -- .test-output/release/lango-project-lango-server-0.2.4.tgz
```

`stage:server` installs the local archive with install scripts disabled, then records its version, registry tarball URL, and exact SHA-512 integrity in Boss's manifest/lock. It does not leave a `file:` dependency or a global npm link. It uses the local npm cache; install/build Server's dependencies first. For a fresh Boss checkout with no compiler installed yet, first install that local Server tarball with `npm install --ignore-scripts /absolute/path/to/server.tgz`, then run `stage:server` to normalize the dependency back to the registry release.

If Server's packaged contents change, pack and stage it again. Do not reuse the old lock integrity for a different archive with the same version.

## 3. Run source and package checks

Use an isolated PostgreSQL database where the test role may create schemas:

```sh
npm test
LANGO_TEST_POSTGRES='postgresql://user@127.0.0.1/test_database' npm run test:postgres
LANGO_TEST_POSTGRES='postgresql://user@127.0.0.1/test_database' \
LANGO_TEST_SERVER_PACKAGE="$PWD/.test-output/release/lango-project-lango-server-0.2.4.tgz" \
npm run test:package
```

Run build/test commands sequentially within the same package; its build cleans `dist/`.

The package test:

- Packs the current Boss build, documentation, and compiled reports application.
- Checks the Server archive against the committed lock integrity.
- Installs the real tarballs in a temporary directory outside the checkout, with only production dependencies and no install scripts.
- Runs a second clean production `npm ci --offline --omit=dev --ignore-scripts` against Boss's exact manifest/lock, using the staged cache.
- Verifies the production dependency tree does not contain the compiler and restricts runtime PATH so `lango` cannot be found.
- Copies only the example's compiled files/XML/package metadata, then runs setup, HTTP, the installed worker binary, and the operator CLI.
- Exercises automatic client registration, owner/foreign-client reads, scheduled `job_user`, retry with original client identity, queue/schedule pause/resume, queued cancel, audit, submission quota, and live client rejection.
- Checks graceful shutdown and removes only its own temporary directory and application schemas.

The test uses accelerated second-precision scheduling only in its isolated copy; the shipped example remains a one-minute schedule. The worker/operator run without the HTTP signing key. `npm ci` keeps a manifest/lock mismatch as an error and does not rewrite the lockfile. See the [npm ci documentation](https://docs.npmjs.com/cli/v11/commands/npm-ci/).

## 4. Review the tested artifacts

The staging directory contains:

```text
.test-output/release/
    lango-project-lango-server-0.2.4.tgz
    lango-project-lango-boss-0.1.0.tgz
    release-manifest.json
```

The manifest records archive paths and SHA-512 integrity values; `verified: true` is set after the full package flow succeeds. These are ignored local artifacts, not committed generated JavaScript. Review and commit the source/manifests/docs in their respective repositories. Changing Boss package contents afterward requires rerunning its package test before publication.

## 5. Publish Server, then Boss

Publish the **tested tarballs** from the `lango-project` parent directory, rather than silently rebuilding a different artifact:

```sh
npm publish lango-boss/.test-output/release/lango-project-lango-server-0.2.4.tgz --access public
npm view @lango-project/lango-server@0.2.4 dist.integrity
npm publish lango-boss/.test-output/release/lango-project-lango-boss-0.1.0.tgz --access public
```

Compare the reported Server integrity with the release manifest/lock before publishing Boss. npm supports publishing tarball paths; see [npm publish](https://docs.npmjs.com/cli/v11/commands/npm-publish/). An already published name/version cannot be replaced with different contents; prepare a new version and update the dependency/lock if needed.

The offline package checks do not claim the new version is already available on the registry. After publication, verify a fresh registry installation separately:

```sh
mkdir registry-check
cd registry-check
npm install --omit=dev --ignore-scripts @lango-project/lango-boss@0.1.0 @lango-project/lango-server@^0.2.4
npx --no-install lango-boss check /path/to/application
```

## Local use before publication

The same artifacts can be installed in a new application without publishing either package:

```sh
npm install --omit=dev --ignore-scripts \
  /absolute/path/to/lango-project-lango-server-0.2.4.tgz \
  /absolute/path/to/lango-project-lango-boss-0.1.0.tgz
```

Copy `node_modules/@lango-project/lango-boss/examples/reports` into a separate application directory and follow its README. Runtime installation needs neither npm linking nor the compiler. Third-party dependencies may be downloaded normally if they are not already cached.
