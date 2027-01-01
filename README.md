# mirondome-scan: AI exposure and sensitive data scanner

`mirondome-scan` is a single, small program with two scans:

- `mirondome-scan` shows which AI coding tools run on a machine, which keys those
  agents can read, and which agents run without approval prompts.
- `mirondome-scan data <folder>` shows which files hold sensitive data: see
  [Find sensitive data in files](#find-sensitive-data-in-files).

It needs no server, no account and no network.

## What it does and does not do

**Reads** (only):
- Configuration of Claude Code, Codex, Cursor, VS Code AI extensions, Claude
  Desktop and Ollama: settings, MCP servers, skills, plugins, local models.
- Credential files that every agent inherits: `~/.aws/credentials`, the
  GitHub CLI config, `.git-credentials`, `.netrc`, `.npmrc`, `.pypirc`,
  Docker's `config.json`, and shell startup files (`.zshrc`, `.bashrc`, …).
- Its own environment variables.
- With `--history` only: local Claude Code and Codex transcripts, to count
  secrets and data classes in them.
- With `data` only: the files of the folders you name.

**Never**:
- Records a secret value, a prompt, a file's content or a snippet. The report
  holds the kind of each secret (for example "AWS access key"), where it is,
  how many there are and how old the file is.
- Sends anything anywhere. It opens no network connection and starts no
  other program.
- Changes anything on the machine. It writes only its two report files.

The source of `crates/scan` and `crates/detect` is available to your security
team for review under NDA.

## Get it and verify it

Download the archive for your platform from
[the releases page](https://github.com/amironi/mirondome-scan/releases), with `SHA256SUMS`
and `SHA256SUMS.sigstore.json`. Before running it:

```bash
cosign verify-blob --bundle SHA256SUMS.sigstore.json \
  --certificate-identity-regexp '(?i)^https://github\.com/amironi/mirondome/\.github/workflows/release-scanner\.yml@refs/tags/scan-v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS      # shasum -a 256 on macOS
```

The release also carries a CycloneDX SBOM that lists every component linked
into the binary. The binaries are not yet signed with an Apple Developer ID or
a Windows code-signing certificate; deploy through MDM, or on macOS clear the
quarantine flag after verifying (`xattr -d com.apple.quarantine mirondome-scan`).

## Run it on one machine

```bash
mirondome-scan --out ~/Desktop
```

It writes two files:
- `mirondome-scan-<host>-<date>.html`: the report. Open it in a browser. It
  makes no external requests and prints cleanly.
- `mirondome-scan-<host>-<date>.json`: the same data for merging, and for
  import into the MironDome server later.

Add `--history` to include local agent transcripts (`--history-days <n>` sets
the window for data classes; default 30):

```bash
mirondome-scan --history --out ~/Desktop
```

On Windows, run `mirondome-scan.exe` from PowerShell the same way.

## Run it on many machines

1. Push the binary with your MDM (Intune, Jamf, …) and run it as the logged-in
   user, writing the JSON to a share: `mirondome-scan --out \\fileserver\ai-scan`.
   It must run as the user, because it reads the user's home directory.
2. Merge the JSON files into one fleet report:

```bash
mirondome-scan merge /path/to/ai-scan --out .
```

The fleet report counts machines per finding, key kind, AI tool and MCP
server. When a machine was scanned more than once, the newest report counts.

## Find sensitive data in files

`data` checks the files of one or more folders, or a mounted share, for
sensitive data:

```bash
mirondome-scan data /mnt/finance /mnt/hr --out ~/Desktop
```

It writes `mirondome-data-<host>-<date>.html` and `.json`, with the path of each
file, what kind of data it holds and how many values. The values themselves are
never written.

**Looks for:** payment cards, IBANs, Israeli identity numbers and bank accounts,
keys and tokens in a known provider format, and lists of 25 or more e-mail
addresses, Israeli phone numbers, license plates or IP addresses.

**Does not look for:** health information (so it does not cover HIPAA), names,
postal addresses, identity numbers of other countries, and passwords with no
known format.

**Reads:** text files in UTF-8, UTF-16 or Windows-1255 (CSV, JSON, SQL, logs,
source code) and `docx`, `xlsx` and `pptx`. PDF, legacy Office, archives,
databases, password-protected files, files kept online only and files over 64 MB
(`--max-mb` changes it) are listed as **not fully read**. Images and media are
counted. `node_modules`, `.git` and similar folders are skipped.

**Possible matches** are numbers with a valid check digit and nothing that says
what they are. One random number in ten passes a check digit, so most are order
numbers and the like; the report keeps them apart.

Run it as a user who may read the folders. It opens only what that user can.

## Reading the report

1. **Exposed keys** comes first: secrets written in plain text in AI tool
   configs, long-lived credentials every agent inherits, and (with
   `--history`) secrets still stored in transcripts.
2. **AI tools on this machine**, and where their conversations go (Anthropic,
   AWS Bedrock, Azure OpenAI, a custom endpoint, …).
3. **Agents without brakes**: settings that let an agent run commands without
   asking.
4. **MCP servers, skills and plugins**, with publisher, transport, network
   access, plaintext secrets, version pinning and risk.
5. **What to do first**, then **About this scan**, which lists every source
   and whether it was found, absent, or could not be read.

## Exit codes

`0` success, `1` an error (for example the output folder is not writable),
`2` invalid arguments.
