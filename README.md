# D&D Wiki 5e ? 5eTools Archive

Single-file import of the D&D Wiki 5e homebrew conversion.

## 5eTools import link

Use this URL in **5eTools ? Manage Homebrew ? Load from URL**:

```
https://media.githubusercontent.com/media/FrozenSunlite/dandwiki-5e/3ac4c20/dandwiki-5e.json
```

That is the pinned link for the current archive commit. The latest branch URL is:

```
https://media.githubusercontent.com/media/FrozenSunlite/dandwiki-5e/main/dandwiki-5e.json
```

The branch URL can lag behind GitHub's CDN cache for a few minutes after an update.

The file is stored with Git LFS. The `media.githubusercontent.com` link serves the actual JSON with CORS enabled; the normal `raw.githubusercontent.com` URL would only return the LFS pointer.

The JSON is stored compactly and omits per-entry `wikiPage`, `wikiUrl`, `categories`, the legacy monster `description`, and class `quickBuild` fields. Those fields are not required by 5eTools and removing them keeps the file below 5eTools' 133 MB homebrew storage limit while preserving the actual content.

## Contents

`_meta`, `spell`, `variantrule`, `class`, `monster`, `race`, `optionalfeature`, `subclass`, `background`, `item`, `feat`, `deity`, `trap`, `hazard`, `disease`, `reward`, `book`, `adventure`, `encounter`, `classFeature`, `subclassFeature`.

## Source and license

Converted from [D&D Wiki 5e Homebrew](https://dandwiki.com/wiki/5e_Homebrew). The source text is licensed under the [GNU Free Documentation License 1.3](https://dandwiki.com/wiki/GNU_Free_Documentation_License_1.3). This repository is a personal archive and is not affiliated with D&D Wiki or 5eTools.
