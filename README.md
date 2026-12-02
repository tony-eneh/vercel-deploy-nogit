# vercel-deploy-nogit

Keep your repository private and still deploy it on Vercel's free Hobby plan.

On Hobby, Vercel blocks deployments of private repositories it cannot match to
you: a repository owned by a GitHub organisation, or commits authored by anyone
other than the account owner. The usual way out is the Pro plan, per seat, per
month. This package deploys from the Vercel CLI without attaching git metadata,
so the deployment is an ordinary CLI upload: the repository stays private, it
never needs to be connected to Vercel, and the free plan accepts it.

```bash
npm i -D vercel-deploy-nogit
```

```jsonc
// package.json
"scripts": {
  "deploy": "vercel-deploy-nogit --prod --yes"
}
```

No dependencies. Works on Windows, macOS and Linux.

## The problem this solves

Vercel refuses the deployment and tells you:

> The deployment was blocked because the commit author doesn't have permission
> to create deployments for this project.

You get this when the Vercel CLI can read a git repository but Vercel cannot
match the commit author to a user with deploy rights on the project. On the
Hobby plan that is the normal state of a private repository that belongs to an
organisation, or that other people commit to, because Hobby only builds
private repositories its one owner commits to. The other common causes: the
Vercel account has no git provider connected, or the project is not connected
to the repository.

The failure is badly disguised. `vercel ls` shows the deployment as `UNKNOWN`
with a zero millisecond build, and no build logs, so it reads like a stuck
queue or a broken build. The real reason appears only in the deployment's API
response, as `state: BLOCKED` with an `errorMessage`.

## Who it is for

- **A private repository on the free plan.** Organisation-owned repositories,
  repositories with collaborators, client work you cannot make public. You keep
  the code private and pay nothing.
- **A repository you cannot or will not connect to Vercel.** A personal account
  that will never be linked to the committer, a one off deploy from a machine
  that is not the usual one, CI that deploys with a token.

If you can connect the repository and every committer is on the Vercel team,
do that instead: it also gives you push to deploy and preview URLs per branch,
which this package does not.

**What it costs you:** deployments made this way carry no commit information, so
the Vercel dashboard will not show the branch, the message or the author. You
deploy with a command (`npm run deploy`, or a CI step) instead of on push.

**What it is not:** this is not a way around authentication or authorisation.
The deploy still needs a valid Vercel token with rights to the project, and it
fails without one. Deploying a directory that is not a git repository is
ordinary supported Vercel behaviour; this makes an existing directory look like
one for the length of a single command. Hobby's own terms still apply (it is
for personal, non-commercial projects).

## Usage

```bash
vercel-deploy-nogit --prod --yes
vercel-deploy-nogit --dry-run --prod
vercel-deploy-nogit --strategy=park -- --prod --archive=tgz
```

Anything the tool does not recognise is passed to `vercel deploy` untouched. Put
`--` before any Vercel argument that collides with an option below.

| Option | Meaning |
| --- | --- |
| `--strategy=env\|park` | How to hide the metadata. Default `env` |
| `--cwd=<dir>` | Directory to deploy. Default: the current one |
| `--vercel-bin=<path>` | Vercel CLI to run. Default `vercel`, preferring a local `node_modules/.bin` |
| `--dry-run` | Print what would run, run nothing |
| `--help`, `-h` | Usage |
| `--version` | Version |

The exit code is the Vercel CLI's own, so this drops into CI unchanged.

## How it works

The Vercel CLI calls `createGitMeta()` on every deploy. There is no flag or
environment variable to skip it. But it collects the commit through
`git-last-commit`, which shells out with `exec(command, { cwd })` and does not
pass `env`, so the child git process inherits the environment of whatever
spawned `vercel`. And if that git call fails, `createGitMeta` returns
`undefined` and no metadata is attached.

So the default **`env` strategy** spawns `vercel` with `GIT_DIR` pointed at a
path under the temp directory that is never created. Git refuses to run, the
metadata collection gives up, and the deploy goes out clean.

Nothing is written, moved or deleted. There is no cleanup step that can fail, so
a crash or a `kill -9` leaves your repository exactly as it was. `GIT_DIR` also
overrides repository discovery, so it works when the repository is a parent
directory rather than the one you are deploying.

### The park strategy

`--strategy=park` moves `.git` aside for the duration instead, which is the
older way of doing this. It is kept as a fallback in case a future Vercel CLI
stops inheriting the environment. Prefer `env`.

It restores `.git` from an exit handler that also covers `SIGINT`, `SIGTERM`,
`SIGHUP`, `SIGBREAK` and uncaught exceptions, retries the rename when Windows
has the directory locked by an editor or a file watcher, and recovers a `.git`
left parked by an earlier interrupted run. It still cannot survive `SIGKILL`,
and it cannot hide a parent repository, so it refuses that case rather than
deploying something that will be blocked anyway.

## Programmatic use

```js
import { deployWithoutGitMetadata, withoutGitMetadata } from "vercel-deploy-nogit";

const { exitCode } = await deployWithoutGitMetadata({
  args: ["--prod", "--yes"],
  cwd: process.cwd(),
});

// The general primitive, if some other tool has the same problem.
await withoutGitMetadata(({ env }) => spawn("some-tool", [], { env }));
```

## Licence

MIT
