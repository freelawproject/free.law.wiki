## IMPORTANT

These instructions apply once PR [#378](https://github.com/freelawproject/free.law/pull/378) is merged. Before that, the page and file paths described here won’t exist yet.

---

We store presentations as structured data in JSON so they can appear automatically on the website in the `/presentations/` page. To add a new presentation, you’ll just need to edit one file and optionally upload your slides or other documents.

You'll need to create a PR, but you can do it directly from your browser. Just follow these steps:

1. Log into GitHub.
2. Open the [list of presentations][presentations-list]. This is a JSON file you can modify to tweak, remove or add entries.
3. Click the button to "Edit this file" or press the <kbd>E</kbd> key in your keyboard. The file will now be editable in place.
<img width="800" alt="image" src="https://github.com/user-attachments/assets/e9baf8c5-ccee-4d73-a0d7-07a6fd9dfa51" />

4. Now you can edit the file and add the new presentations.
    1. You can either generate the JSON code [here][json-generator], or copy the following code snippet and fill it in with the appropriate data manually.
    2. Add the generated code at the top of the file, but right after the first `[` so newer presentations appear first in the page.
    3. For links to `free.law` pages, don't use the full URL; instead, use everything right _after_ `https://free.law`, for example this page https://free.law/volunteer should be linked as `/volunteer` (don't forget the initial `/`!)
    3. **Important**: please note the code snippet below ends with a comma, but the code generated via the JSON generator link will not; you'll want to make sure the presentations are separated by commas!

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
<p align="center">
<img width="350" alt="Screenshot from 2025-10-31 20-07-33" src="https://github.com/user-attachments/assets/2b87320c-da03-4887-a50e-ef16f29c9666" />
</p>

6. A popup should appear. Select "Create a new branch for this commit and start a pull request". You can also edit the other fields like "Commit message" or "Extended description" to describe the changes you made, but this is optional.
7. Click "Commit changes", and you will be redirected to a page to create a new PR. Again you can edit the title and description if necessary, then click "Create pull request".
8. That's it! Once the PR is created, a preview will be generated after a few minutes. You can find the link in the comments (netlify), and you can make sure that the changes look as expected.

### Uploading slides and other documents

You can link to any file you want, but you'll need to save it in the repo. To do this:

1. In the PR created above, right below the title you should see: "`<username>` wants to merge X commits into `main` from `<your-branch-name>`". Click `your-branch-name` or copy the name (note the branch name will probably be something like `<username>-patch-1` unless you changed it manually).
<p align="center">
<img width="766" height="54" alt="image" src="https://github.com/user-attachments/assets/fa521d18-cbe6-40d9-afc6-8f7b5f0c5671" />
</p>

2. You should be redirected to what looks like the main page of the repo with all the files in it, but it will have the changes you added. You can also get here from the main page of the repo by clicking the button that says `main` below the name of the repo, then select your branch.
<p align="center">
<img width="400" alt="Screenshot from 2025-10-31 20-37-07" src="https://github.com/user-attachments/assets/232d331b-c887-4990-93a9-289f92cad07b" />
</p>

3. Browse the files by going to `public`, then `pdf`, and finally `presentations`. Alternatively, you can go to this URL `https://github.com/freelawproject/free.law/tree/<your-branch-name>/public/pdf/presentations` after changing `<your-branch-name>` with the branch name identified in step 1.
4. While in the `public/pdf/presentations` folder, click the "Add file" button at the top right corner of the page, and select "Upload files".
<p align="center">
<img width="300" alt="Screenshot from 2025-10-31 20-27-26" src="https://github.com/user-attachments/assets/900309a9-da0b-4095-ab18-3e7b3ada6ac0" />
</p>

5. You'll be redirected to a page to add new files. Before uploading your files, make sure the option below the description box says "Commit directly to the `<your-branch-name>` branch". If instead it says "You can't commit to `main` because it is a protected branch", check out the URL and replace `main` with the name of your branch.
6. You can drag and drop the files, or click "choose your files" and select from your computer.
7. Click "Commit changes".
8. Your PR is now updated!

### Editing a PR

If the presentation metadata needs to be changed again, you forgot to add something, or the presentations page preview doesn't load properly, **you don't need to do it all over again**, you can simply edit the PR directly from the browser.

1. Go to the "Files changed" tab in the PR.
<p align="center">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/29236ac6-f371-447b-b794-7fe8edb89e59" />
</p>

2. Click the three dots in the `lib/presentations.json` file, then "Edit file".
<p align="center">
<img width="300" alt="Screenshot from 2025-10-31 20-42-25" src="https://github.com/user-attachments/assets/dc3f7402-ed9b-441f-887e-f95887fa81a5" />
</p>

3. Edit the file as needed, then click "Commit changes..."
4. Unlike the first changes, instead of "Create a new branch..." you need to select "Commit directly to the `<your-branch-name>` branch"
5. That's it, you've updated your PR! The preview will be updated in a few minutes so you can make sure your changes look as expected (please note there will be no new comment this time, you'll know it's ready when the PR icon goes from a yellow dot to a green check: <img width="37" height="36" alt="image" src="https://github.com/user-attachments/assets/54b31cf8-0a25-466d-9cee-0f8bc0bf0761" /> )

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
[json-generator]: https://claude.ai/public/artifacts/e20a1ccf-d9d9-4253-bbe3-1da2c04a8cee