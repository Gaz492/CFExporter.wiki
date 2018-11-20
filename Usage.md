If you would like a repo to create a twitch export everytime a change is made to the repo please follow this guide.

# Repo Setup

### Step 1
After creating a repo or to enable auto exporting on an existing repo hover over the `Settings` link in the side bar and click `Integrations`.

---
### Step 2
- Set the URL to `https://ci.gaz492.uk/project/Pack%20Build` and the secret to `0bd3d15dd8fca23b0de8f6b1a3976289`
- Make sure that the Trigger `Push events` is ticked
- Make sure that `Enable SSL verification` is also ticked
![firefox_2018-10-06_16-15-32](/uploads/fb025b889741a62046613a1c2c674ff3/firefox_2018-10-06_16-15-32.png)

---
### Step 3
The repo will need to contain a config file named `.build.json`.
This file contains the settings and values that will be used to create the export.

You can use the following template for the `.build.json`

```json
{
    "packAuthor": "FTB",
    "minecraftVersion": "1.12.2",
    "forgeVersion": "14.23.4.2756",
    "includes": ["config", "options.txt", "map", "resources", "options.txt"]
}
```

| Object | Type | Value |
| ------ | ---- | ----- |
| `packAuthor` | `String` | Sets the author of the pack |
| `minecraftVersion` | `String` | Sets the minecraft version to use |
| `forgeVersion` | `String` | Defines the forge version to use |
| `includes` | `String Array` | Array defining the files/folders to include in the export |

# Issues

If you are having issue or unable to setup integrations please contact @Gaz on Discord
