# Release notes

This directory holds the release notes of Ceph.

- `next/`: the note files of the next release. Each change adds one new
  note file.
- `release/`: the merged note file of each release, `<version>.yaml`.
- `sections.yaml`: the section list. It gives each section key and its
  title.
- `generate-release-doc.py`: the script that checks the note files and
  compiles them into one document.
- `requirements.txt`: the Python modules that the checks and the tests of this directory need.

## Add a note file

Add one new file to `next/` for each change that users or operators see.
Give the file a unique name that ends in `.yaml`, for example
`i71270-mds-damaged-messages.yaml`. Copy this example:

```yaml
release-notes:
  section:
    cephfs:
      notes:
        - |
          The MDS now logs expanded error messages when it enters a damaged
          state. See [issue 71270](https://tracker.ceph.com/issues/71270).
        - highlight: true
          text: |
            The MDS can now do a new important thing. Set `mds_new_thing` to
            `true` to enable it.
```

Check the note files before you push the change:

```bash
pip install -r ReleaseNotes/requirements.txt
ReleaseNotes/generate-release-doc.py check
```

## More information

The page [Release Notes](https://docs.ceph.com/en/latest/dev/release-notes/)
gives the format of a note file, the rules for the text, the section list,
the commands and the procedures of the release manager. The source of the
page is [`doc/dev/release-notes.rst`](../doc/dev/release-notes.rst).
