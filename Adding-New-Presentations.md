## IMPORTANT

These instructions apply once PR [#378](https://github.com/freelawproject/free.law/pull/378) is merged. Before that, the page and file paths described here won’t exist yet.

---

We store presentations as structured data in JSON so they can appear automatically on the website in the `/presentations/` page. To add a new presentation, you’ll just need to edit one file and optionally upload your slides or other documents.

You'll need to create a PR, but you can do it directly from your browser. Just follow these steps:

1. Log into GitHub.
2. Open the [list of presentations][presentations-list]. This is a JSON file you can modify to tweak, remove or add entries.
3. Click the button to "Edit this file"
4. At the top of the file, but right after the first `[`, copy the following content and fill it in with the appropriate data:

```
  {
    "title": "",
    "location": "",
    "date": "YYYY-MM",
    "presenters": [
      {
        "name": "",
        "role": ""
      },
      {
        "name": "",
        "role": ""
      },
      {
        "name": "",
        "role": ""
      }
    ],
    "buttons": [
      {
        "url": "",
        "label": ""
      },
      {
        "url": "",
        "label": ""
      }
    ]
  },
```

5. Once the data is filled in, click "Commit changes...".
6. A popup should appear. Select "Create a new branch for this commit and start a pull request". You can also edit the other fields like "Commit message" or "Extended description" to describe the changes you made, but this is optional.
7. Click "Commit changes", and you will be redirected to a page to create a new PR. Again you can edit the title and description if necessary, then click "Create pull request".
8. That's it! Once the PR is created, a preview will be generated after a few minutes. You can find the link in the comments (netlify), and you can make sure that the changes look as expected.

### Uploading slides and other documents

You can link to any file you want, but you'll need to save it in the repo. To do this:

1. In the PR created above, right below the title you should see: "`<username>` wants to merge X commits into `main` from `<your-branch-name>`". Click `your-branch-name` or copy the name (note it will have another name, probably something like `<username>-patch-1`).
2. You should be redirected to what looks like the main page of the repo with all the files in it, but it will have the changes you added. You can also get here from the main page of the repo by clicking the button that says `main` below the name of the repo, then select your branch.
3. Browse the files by going to `public`, then `pdf`, and finally `presentations`.
4. Click the "Add file" button at the top right corner of the page, and select "Upload file".
5. You'll be redirected to a page to add new files. Before uploading your files, make sure the option below the description box says "Commit directly to the `<your-branch-name>` branch". If instead it says "You can't commit to `main` because it is a protected branch", check out the URL and replace `main` with the name of your branch.
6. You can drag and drop the files, or click "choose your files" and select from your computer.
7. Click "Commit changes".
8. Your PR is now updated!

### Editing a PR

If the presentation metadata needs to be changed again, you forgot to add something, or the presentations page preview doesn't load properly, **you don't need to do it all over again**, you can simply edit the PR directly from the browser.

1. Go to the "Files changed" tab in the PR.
2. Click the three dots in the `lib/presentations.json` file, then "Edit file".
3. Edit the file as needed, then click "Commit changes..."
4. Unlike the first changes, instead of "Create a new branch..." you need to select "Commit directly to the `<your-branch-name>` branch"
5. That's it, you've updated your PR!

### Important notes

JSON is a file format with a very specific syntax, so it's easy to break things. Make sure not to delete any characters from the file (every comma matters!)

| Syntax | Description                                                                                                                              | Caveats                                                                  | Example                                                      |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| `[ ]`  | Denotes a list of items, separated by commas. An item can be text surrounded by `" "`, another list, or an object (see below)            | The last item should not be followed by a comma.                         | `["first", "second", "third"]`                               |
| `{ }`  | Denotes an "object" with a set of "key-value pairs". Think of it as an item with its metadata, where each key represents a field. | Same as the list: last key-value pair should not be followed by a comma. | `{"first-key": "some value", "second-key": "another value"}` |

Common pitfalls:
- Missing comma between objects.
- Extra comma at the end.
- Unmatched braces/brackets.
- Missing quotes around keys or values.

[presentations-list]: https://github.com/freelawproject/free.law/blob/main/lib/presentations.json
