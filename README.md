# vamp_archive

Create a ZIP of small, authorized UTF-8 exports in memory. Blood 0.0.24 supplies the `zip` library. This package needs no host capabilities.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Choose a private destination if your app retains an export.

Run from a generated Vampiric app with Blood 0.0.24.

```sh
blood pkg add github:VampiricHQ/vamp_archive@v0.0.1
vamp check
vamp test
```

For a vendored alternative, copy `package.blood` and `archive.blood` into `vendor/vamp_archive/` in a generated app. Add `"vendor/vamp_archive"` to its `workspace.blood` members and `Dep { name: "vamp_archive", caps: [] }` to its `package.blood` dependencies. Run `blood pkg lock`, `blood check` and `blood test` at the app root. Run `blood check && blood lint && blood test` here to verify the package independently.

## Build a contact export

In the export job, recheck the requester's permissions and load the contact and related rows within the same organization. Select and redact fields, escape spreadsheet formulas and render each document before packaging it.

```blood
let bytes = vamp_archive.export_zip([
    vamp_archive.File { name: "contact.json", content: "{\"name\":\"Zoë\"}" },
    vamp_archive.File { name: "orders.csv", content: "number,total_cents\r\nA-1,1200\r\n" },
    vamp_archive.File { name: "README.md", content: "Contact export\n" },
])?
```

On success, store the returned `Vec<u8>` privately with media type `application/zip`. Authorize every download and expire the export. Never log the contents. On `ArchiveError`, fail the job without publishing a partial file.

## Boundaries

- The input must have 1–256 documents. Each content string may contain at most 8 MiB and the total may reach 32 MiB, measured before compression. To lower the limits, pass a second argument such as `vamp_archive.Limits { max_files: 10, max_total_bytes: 1048576 }`.
- Use flat filenames up to 128 ASCII bytes. Begin with a letter or digit. Other characters may include underscores, dashes and periods. Repeated periods, trailing periods, device names and case-insensitive duplicates are rejected.
- The output is deterministic for the same ordered input and toolchain. The caller holds the input while the package builds compressed entries and serializes the archive. Budget worker memory for all three. Use separate streaming work for large organization exports.
- ZIP import, filesystem extraction, encryption, data selection and attachment storage are outside this package.
