# gitlab-toolbox-ee

Hardened [GitLab toolbox](https://gitlab.com/gitlab-org/build/CNG/-/tree/master/gitlab-toolbox)
container image for GitLab backup jobs (`gitlab-backup` uploads to object
storage via the bundled s3cmd).

Default base image: `registry.jihulab.com/gitlab-cn/build/cng-images/gitlab-toolbox-jh:v19.5.6`
(JiHu / 极狐 GitLab). Override at build time with `--build-arg BASE_IMAGE=...`,
e.g. the official EE image `registry.gitlab.com/gitlab-org/build/cng/gitlab-toolbox-ee:v19.5.6`.

## What it patches

s3cmd 2.4.0 (bundled in the toolbox image) verifies uploads by comparing the
ETag returned by the object store with the locally computed MD5 hexdigest,
**case-sensitively** (`S3/S3.py`, `send_file()`):

```python
if ('-' not in md5_from_s3) and (md5_from_s3 != md5_hash.hexdigest()) and ...
```

Object stores that return UPPERCASE hex etags make every upload fail with
`MD5 Sums don't match!`, aborting `gitlab-backup`. The image build patches
that single line in place to compare `md5_from_s3.lower()` — case-insensitive,
still skipping multipart (`-`) ETags and KMS-encrypted objects.

## Why patch in place instead of copying a full S3.py

- Future base-image bumps keep all upstream s3cmd fixes; only this one line
  changes semantics.
- A silent no-op is impossible: `grep` fails the build if upstream ever
  rewrites the target line, and `py_compile` fails it if the patch corrupts
  the file.
- The `S3` package path is resolved at build time via `S3.__path__[0]`, so a
  python version bump in the base image needs no Dockerfile edit.
- The patch runs as `root` (site-packages is root-owned); the image default
  user `git:git` is restored afterwards.

## Upgrade procedure

1. Bump `BASE_IMAGE` in the `Dockerfile`.
2. Build. If the bundled s3cmd changed the target line, the build fails at
   the `grep` guard — re-evaluate the patch against the new s3cmd source.
3. Tag `v*` to publish a release image (or merge to `main` for `canary`).

Verified base images (S3.py extracted from the published image layer and
byte-compared against the matching official s3cmd sdist on PyPI):

| Base image | python | bundled s3cmd | S3.py == PyPI sdist | target line |
|---|---|---|---|---|
| `gitlab-toolbox-jh:v16.1.8` | 3.8.16 | 2.3.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.2.11` | 3.9.17 | 2.3.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.3.9` | 3.9.17 | 2.3.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.4.7` | 3.9.18 | 2.3.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.5.10` | 3.9.18 | 2.3.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.6.10` | 3.9.18 | 2.3.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.7.10` | 3.9.18 | 2.3.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.8.10` | 3.9.18 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.9.11` | 3.9.18 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.10.10` | 3.9.18 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v16.11.10` | 3.9.19 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.0.8` | 3.9.19 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.1.8` | 3.9.19 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.2.9` | 3.9.19 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.3.7` | 3.9.19 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.4.6` | 3.9.20 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.5.5` | 3.9.20 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.6.5` | 3.9.20 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.7.7` | 3.9.20 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.8.7` | 3.9.20 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.9.8` | 3.9.21 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.10.8` | 3.9.21 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v17.11.7` | 3.9.22 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.0.6` | 3.9.22 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.1.6` | 3.9.23 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.2.8` | 3.9.23 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.3.6` | 3.9.23 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.4.6` | 3.9.23 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.5.7` | 3.9.23 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.6.8` | 3.9.23 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.7.7` | 3.9.23 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.8.11` | 3.9.23 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.9.8` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.10.8` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v18.11.14` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v19.0.11` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v19.1.10` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v19.2.10` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v19.3.9` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v19.4.8` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |
| `gitlab-toolbox-jh:v19.5.6` | 3.12.12 | 2.4.0 | ✅ | unique, no `.lower()` |

Images are published to `ghcr.io/aiopsclub/gitlab-toolbox-ee` on pushes to
`main` (`canary` tag) and `v*` tags (release) via GitHub Actions.
