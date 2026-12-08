# StreamHub Websites

Private backup and shared website list for StreamHub. The Android app reads and writes `websites.json`.

## Edit from a PC

1. Open this repository on GitHub.
2. Open `websites.json`, then click the pencil icon.
3. Add, edit, or remove objects inside the `sites` array.
4. Click **Commit changes**.
5. On the phone, open StreamHub → Settings → Website Saya → **Backup website ke GitHub** → **Pulihkan GitHub → HP**.

To publish websites saved on the phone, choose **Backup HP → GitHub** first.

## File format

```json
{
  "version": 1,
  "updatedAt": 0,
  "app": "StreamHub",
  "sites": [
    {
      "name": "Example",
      "url": "https://example.com/",
      "currentUrl": "https://example.com/",
      "category": "website",
      "tags": ["custom"],
      "visible": true,
      "adult": false,
      "autoUpdate": true,
      "order": 0
    }
  ]
}
```

### Fields

- `name`: label shown in StreamHub.
- `url`: stable website address. Must be HTTP or HTTPS.
- `currentUrl`: optional last known redirected address.
- `category`: optional category label.
- `tags`: optional array of labels.
- `visible`: `true` to show it, `false` to hide it.
- `adult`: `true` to classify it as Adult.
- `autoUpdate`: whether StreamHub may refresh its local index.
- `order`: lower numbers appear first.

Do not add local index filenames or filesystem paths. Website page indexes are generated and stored separately on each device.

## Important

- This repository should remain **Private**.
- The app uses a Fine-grained Personal Access Token with access to this repository only and **Contents: Read and write** permission.
- Enter the token only inside StreamHub. Never commit or share it.
- GitHub is the shared list. A restore makes the phone's website list match the `sites` array; removing a site from GitHub removes it from the restored list on the phone.
