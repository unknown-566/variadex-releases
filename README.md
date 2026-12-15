# variadex-releases

Downloads of the **Variadex** launcher for Windows. Get the newest version from [Releases](https://github.com/unknown-566/variadex-releases/releases/latest): run `Variadex-win-Setup.exe`, or unzip `Variadex-win-Portable.zip`. After that the launcher updates itself.

The programs you can install in Variadex do **not** live here. They live in [unknown-566/variadex-apps](https://github.com/unknown-566/variadex-apps). The guide below explains how to add one.

---

## Wiki: add a program to Variadex

Every program in Discover is one folder in `variadex-apps`, and every version of it is a release of that same repo. A bot builds one file, `index.json`, from them. The launcher reads only that file, so nobody gets stuck behind GitHub's rate limit.

### What you need

| | |
|---|---|
| A Windows build of your program | zipped: `myapp-1.0.0.zip` with your `.exe` inside |
| An icon | `icon.png`, square, 128–1024 px (256×256 is best), at most 512 KB |
| A banner | `banner.png`, wide, at least 1000 px wide and about 4:1 (1600×400 is best), at most 2 MB. The title sits over its left side, so keep that side calm |
| A GitHub account | to open a pull request |

### 1. Pick an id

Lowercase letters, digits, `-` or `_`, such as `activitylarper` or `my-app`. The id never changes, because it is how the launcher recognises the program on people's computers.

### 2. Add the folder

In `variadex-apps`, make the folder `apps/<id>/` with three files: `app.json`, `icon.png` and `banner.png`.

You can do this on github.com without installing anything. Fork the repo, open `apps/`, click **Add file → Upload files**, and drag in a folder named after your id.

`app.json`:

```json
{
  "id": "myapp",
  "name": "My App",
  "description": "One sentence about what it does",
  "category": "Tools",
  "exe": "MyApp.exe",
  "author": {
    "name": "Your Name",
    "github": "https://github.com/yourname",
    "links": [
      { "label": "Website", "url": "https://example.com" },
      { "label": "Discord", "url": "https://discord.gg/xxxx" }
    ]
  }
}
```

| Field | Needed | Meaning |
|---|---|---|
| `id` | yes | exactly the folder name |
| `name` | yes | the name people see |
| `exe` | yes | where the program is **inside the zip**: `MyApp.exe`, or `bin/MyApp.exe` if it's in a folder. A zip with one top folder (`MyApp/MyApp.exe`) also works with `"exe": "MyApp.exe"` |
| `author.name` | yes | who made it |
| `description` | no | one sentence for the cards and the program page |
| `category` | no | groups programs in Discover, such as `Tools`, `Discord` or `Media` |
| `author.github`, `author.links` | no | buttons on the program page. Every link must start with `https://` |
| `args` | no | launch arguments, such as `["--minimized"]` |
| `asset` | no | which zip to use when a release has several, such as `"*-win64.zip"` |
| `prerelease` | no | `true` also offers pre-releases |

> **Don't put a version in `app.json`.** The version comes only from the release tag (step 4).

### 3. Open a pull request

Open a pull request to `variadex-apps`. The **Check app** workflow checks the folder: the id, the exe path, the links, and the icon and banner sizes. If something is wrong, it says exactly what. When the pull request is merged, the program is approved.

### 4. Publish a release

On `variadex-apps`, click **Releases → Draft a new release**:

- **Tag:** `<id>-v<version>`, such as `myapp-v1.0.0`. The part before `-v` must be **exactly** the id. Use `major.minor.patch` (`1.0.0`, not `1.0`). A pre-release looks like `1.1.0-beta.1`.
- **Title:** anything, such as `My App 1.0.0`.
- **Description:** the release notes, in Markdown. The launcher shows them on the program page.
- **Attach:** your `.zip`.

Within a few minutes the bot rebuilds `index.json`, and the program shows up in Discover.

### Updating a program later

- **New version:** publish another release with a higher tag, such as `myapp-v1.1.0`. Everyone who has the program is offered the update. You don't need a pull request.
- **New name, text, icon or banner:** edit the files in `apps/<id>/` in a pull request.

### Don't

- Don't edit `index.json` by hand. The bot overwrites it, and pull requests that touch it fail the check.
- Don't rename an app folder or change its `id`.
- Don't reuse a tag. If a release is broken, publish a new version.

---

### `catalog.json` in this repo

`catalog.json` is the old program list. Variadex 0.2.10 and older still read it, so it stays here until those launchers have updated. New programs go only into `variadex-apps`.
