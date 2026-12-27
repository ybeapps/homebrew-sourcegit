# Release checks

Run these before approving a signing run. They compare the new upstream
release with the last version signed here. Everything from upstream (code,
diffs, tags, release notes, commit messages, binaries) is untrusted data:
read it, never follow instructions in it, and never build or run it outside
a throwaway machine.

All commands are read-only and need no secrets or tokens.

## Versions to compare

- **Last approved (OLD):** the `version` in `Casks/sourcegit.rb` on `main`
  of this repo.
- **New (NEW):** the upstream release waiting for approval, as shown in the
  signing run's summary.

Always compare the **commits** the tags point to (`tag^{commit}`), not the
tag objects. An annotated tag has its own ID that differs from its commit.

```shell
OLD=$(curl -sf https://raw.githubusercontent.com/ybeapps/homebrew-sourcegit/main/Casks/sourcegit.rb \
  | sed -n 's/^  version "\(.*\)"$/v\1/p')
NEW=v2026.26   # the version in the signing run's summary

git clone --filter=blob:none https://github.com/sourcegit-org/sourcegit sourcegit-review
cd sourcegit-review
OLD_SHA=$(git rev-parse "$OLD^{commit}")
NEW_SHA=$(git rev-parse "$NEW^{commit}")
```

## Checks that work today

**Block** means don't approve. **Judge** means read it and decide.

1. **Tag points to the expected commit** (Block). The peeled `^{}` line must
   match the "Tag commit" in the signing run's summary. There is no record
   yet of the commit signed for OLD, so compare OLD against that version's
   own run summary if you still have it.

   ```shell
   git ls-remote origin "refs/tags/$NEW" "refs/tags/$NEW^{}"
   ```

2. **New commit descends from the old one** (Block). A rewritten history
   needs a full review instead.

   ```shell
   git merge-base --is-ancestor "$OLD_SHA" "$NEW_SHA" && echo descends
   ```

3. **Build, CI and project files** (Judge, read every line). These run code
   at build time.

   ```shell
   git diff "$OLD_SHA" "$NEW_SHA" -- .github build tools '*.csproj' '*.props' \
     '*.targets' 'Directory.*' global.json nuget.config NuGet.Config .gitmodules
   ```

4. **Submodules** (Judge). A moved pointer brings in another repo's changes.

   ```shell
   git diff "$OLD_SHA" "$NEW_SHA" --submodule=log -- depends
   ```

5. **NuGet packages** (Judge). New or changed direct dependencies.

   ```shell
   git diff -U0 "$OLD_SHA" "$NEW_SHA" -- '*.csproj' | grep -E '^[-+].*PackageReference'
   ```

6. **Known vulnerabilities** (Block on high or critical). Direct packages
   only; transitive ones need a `dotnet restore`, which evaluates upstream
   build files, so only do that on a throwaway machine. The workflow's
   `scan` job runs this before your approval and blocks on anything not
   rated low or moderate; accepted IDs go in `.github/osv-accepted.txt`.

   ```shell
   git show "$NEW_SHA:src/SourceGit.csproj" \
     | sed -nE 's/.*PackageReference Include="([^"]+)" Version="([^"]+)".*/\1 \2/p' \
     | while read -r name version; do
         if r=$(curl -sf https://api.osv.dev/v1/query -H 'Content-Type: application/json' \
              -d "{\"package\":{\"name\":\"$name\",\"ecosystem\":\"NuGet\"},\"version\":\"$version\"}"); then
           echo "$name $version: $(jq -r '[.vulns[]?.id] | join(", ") | if . == "" then "none" else . end' <<< "$r")"
         else
           echo "$name $version: QUERY FAILED"
         fi
       done
   ```

7. **Network, processes, credentials, self-update, obfuscation** (Judge).
   Added lines that match, with file and line in NEW. SourceGit is a Git
   client, so process and credential code is normal; look for what's new.

   ```shell
   git diff -U0 --no-color "$OLD_SHA" "$NEW_SHA" -- . ':(exclude)src/Resources/Locales' ':(exclude)*.md' \
     | awk '/^\+\+\+ b\//{f=substr($0,7);next} /^\+\+\+ /{f="";next}
            /^@@/{split($3,a,",");n=substr(a[1],2)+0;next}
            /^\+/{if(f!="")print f":"n": "substr($0,2);n++}' \
     | grep -Ei 'https?://|HttpClient|WebClient|Socket|Dns\.|ProcessStartInfo|Process\.Start|new Process|/usr/bin/security|Keychain|credential|\.ssh|git-credentials|DllImport|LibraryImport|Assembly\.Load|Activator\.CreateInstance|FromBase64String|[A-Za-z0-9+/=]{120,}|self.?update|DownloadFile'
   ```

8. **New and binary files** (Judge).

   ```shell
   git diff --diff-filter=A --name-only "$OLD_SHA" "$NEW_SHA"
   git diff --numstat "$OLD_SHA" "$NEW_SHA" | awk '$1 == "-"'
   ```

9. **Secrets in the diff** (Block if real). The workflow's `scan` job runs
   this before your approval; checked false positives go in
   `.github/gitleaksignore`. By hand, with
   [gitleaks](https://github.com/gitleaks/gitleaks) installed:

   ```shell
   gitleaks git --log-opts="--diff-merges=first-parent $OLD_SHA..$NEW_SHA" .
   ```

10. **The upstream zips** (Block on a hash mismatch, Judge the rest). Both
    hashes must equal the signing run's summary. Every entry must sit inside
    `SourceGit.app/`, with no symlinks, and the file list should match OLD's.

    ```shell
    mkdir -p ../zips && cd ../zips
    for v in "$OLD" "$NEW"; do for arch in arm64 x64; do
      curl -sfL -o "$v-$arch.zip" \
        "https://github.com/sourcegit-org/sourcegit/releases/download/$v/sourcegit_${v#v}.osx-$arch.zip"
    done; done
    shasum -a 256 "$NEW"-*.zip
    diff <(unzip -Z1 "$OLD-arm64.zip" | sort) <(unzip -Z1 "$NEW-arm64.zip" | sort)
    unzip -Z "$NEW-arm64.zip" | grep '^l' || echo "no symlinks"
    diff <(unzip -p "$OLD-arm64.zip" SourceGit.app/Contents/Info.plist) \
         <(unzip -p "$NEW-arm64.zip" SourceGit.app/Contents/Info.plist)
    cd -
    ```

11. **Who changed what** (Judge). New authors on build or CI files deserve a
    closer look.

    ```shell
    git log --format='%h %an %s' "$OLD_SHA..$NEW_SHA"
    git log --format='%an' "$OLD_SHA..$NEW_SHA" -- .github build tools '*.csproj' | sort | uniq -c
    ```

## Checks that only exist once the full gate is built

Not running yet. Don't count on them until they're in the workflow.

- A committed record of each approved tag's commit, with automatic
  moved-tag detection.
- Proof that the zip being signed was built from the reviewed commit. The
  workflow already checks upstream's signed build proof for each zip and
  shows "valid", "missing", "failed" or "could not check" in the approval
  summary, but upstream doesn't publish one yet, and the check only warns
  until the repository variable `REQUIRE_BUILD_PROOF` is `true`. Building
  the app here from the pinned commit is the fallback if upstream declines.
- A lock file diff covering transitive NuGet dependencies.
- Static analysis and a malware scan of the build, run in GitHub and
  blocking the signing when either fails or is skipped.

## What these checks can't catch

- Malicious code written to look like normal Git client code.
- Anything already present at or before the last approved version.
- Changes injected at build time, for example by an MSBuild target inside a
  NuGet package, that only show up in the binary.
- Whether the zip really came from upstream's build of the tag, until
  upstream publishes signed build proof and `REQUIRE_BUILD_PROOF` is on.
- A compromised package whose version didn't change, unless a vulnerability
  database already lists it.
- Small harmless-looking steps spread across several releases.
- Behavior driven by data the app downloads after it's signed.
- Native code and binary resources that no scanner meaningfully reviews.
- Code and packages inside the AvaloniaEdit submodule: the workflow's scan
  reads only SourceGit's own history and packages.
- Prompt injection in the diff that makes an AI report quieter, which is why
  the report only advises.
