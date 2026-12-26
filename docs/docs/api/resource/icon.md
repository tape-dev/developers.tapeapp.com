# Icon

> Use an icon object to set the icon of an app, of the records of a database app, of a workspace, of a record layout, of a field, or of an option of a category or status field.

Use an icon object to set the icon of an app, of the records of a database app, of a workspace, of a record layout, of a field, or of an option of a category or status field.

Icons represent apps, records, workspaces, fields and options in the Tape web and mobile apps. This is where the API reads and writes them:

| Icon of | Request key | Where responses return it |
| --- | --- | --- |
| An app | `icon` when you [create](https://developers.tapeapp.com/docs/api/resource/app#create-an-app) or [update](https://developers.tapeapp.com/docs/api/resource/app#update-an-app) an app | `config.icon` of the app |
| The records of a database app | `item_icon` when you create or update an app | `config.item_icon` of the app |
| A workspace | `icon` when you [create](https://developers.tapeapp.com/docs/api/resource/workspace#create-a-workspace) or [update](https://developers.tapeapp.com/docs/api/resource/workspace#update-a-workspace) a workspace | `icon` of the workspace |
| A field | `config.icon` of the field, see [Field icon](https://developers.tapeapp.com/docs/api/resource/field/overview#field-icon) | `config.icon` of the field |
| An option | `icon` of an option of a [category](https://developers.tapeapp.com/docs/api/resource/field/category) or [status](https://developers.tapeapp.com/docs/api/resource/field/status) field | `icon` of the option |
| A record layout | `icon` when you [create](https://developers.tapeapp.com/docs/api/resource/record-layout/create-a-record-layout) or [update](https://developers.tapeapp.com/docs/api/resource/record-layout/update-a-record-layout) a record layout | `icon` of the record layout |

Tape has three types of icons:

-   graphic icons, built into Tape, each in one of ten colors
-   emoji icons
-   custom icons, images uploaded in Tape

The API reads and writes graphic icons and emoji icons. Upload custom icons in the Tape web app. An app, workspace, field or option with a custom icon returns no `icon` in the API. A record layout returns it with the `type` `"custom"`. Sending an icon replaces a custom icon.

## Graphic icons

A graphic icon is an icon provided by Tape. Its `id` identifies it.

Tape supports most icons of [Google's Material Design icon library](https://fonts.google.com/icons). To find the ID of an icon there, select the icon, select **Android** and copy the ID from the text field.

For example, [hourglass\_empty](https://fonts.google.com/icons?selected=Material+Symbols+Outlined:hourglass_empty:FILL@0;wght@400;GRAD@0;opsz@24&icon.platform=android) is the icon of an hourglass. An `id` Tape doesn't support returns `400` with `validation`.

Send this object to set a graphic icon:

*Icon*

```json
{
  "id": "hourglass_empty",
  "type": "graphic",
  "color": "blue"
}
```

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `type` | `string` | `"graphic"` for a graphic icon. | `"graphic"` |
| `id` | `string` | ID of the icon in the Material Design icon library. | `"hourglass_empty"` |
| `color` | `string` | Optional. Color of the icon: `"blue"`, `"brown"`, `"gray"`, `"green"`, `"lightgray"`, `"orange"`, `"pink"`, `"purple"`, `"red"` or `"yellow"`. Responses return `color` when the icon has one. | `"blue"` |

**Colors**

-   For an app, the records of a database app and a workspace, send one of the ten names in lowercase. Any other value returns `400` with `input_validation`.
-   For a field and an option, Tape reads the name without case and uses `"gray"` for a name it doesn't know.

## Emoji icons

An emoji icon is a Unicode emoji. Its `emoji` property identifies it.

Send this object to set an emoji icon, here the telephone receiver emoji (U+1F4DE). The example writes it as a JSON escape. You can also send the emoji character itself.

*Icon*

```json
{
  "emoji": "\ud83d\udcde",
  "type": "emoji"
}
```

| Property | Type | Description | Example value |
| --- | --- | --- | --- |
| `type` | `string` | `"emoji"` for an emoji icon. | `"emoji"` |
| `emoji` | `string` | The emoji, as a JSON escape or as the character itself. | `"\ud83d\udcde"` |

> Can I send a string instead of an object?
> 
> Yes, except for a record layout. Tape reads an emoji as an emoji icon and any other text as the `id` of a graphic icon.

## Remove an icon

-   For a field, send `"icon": null` in `config`. For an option, send `"icon": null` in the option. For a record layout, send `"icon": null` when you update it.
-   For an app or a workspace, `null` changes nothing. The app or workspace keeps its icon.

## Icon of a record's app

A [record](https://developers.tapeapp.com/docs/api/resource/record) returns its app as `app`, and a [relation field](https://developers.tapeapp.com/docs/api/resource/field/relation) returns each linked app as `referenced_apps[].app`. The `icon` of these previews is a plain string from an older icon setting, for example `"assignment"`. It doesn't follow the icon object of the app. Read the icon of an app from `config.icon` with [Retrieve a single app](https://developers.tapeapp.com/docs/api/resource/app#retrieve-a-single-app).

## Next steps

[

App

set the icon when you create or update an app.

](https://developers.tapeapp.com/docs/api/resource/app)[

Workspace

set the icon when you create or update a workspace.

](https://developers.tapeapp.com/docs/api/resource/workspace)[

Field

set the icon of a field.

](https://developers.tapeapp.com/docs/api/resource/field/overview#field-icon)[

Category field

set the icon of an option.

](https://developers.tapeapp.com/docs/api/resource/field/category)[

Status field

set the icon of a status option.

](https://developers.tapeapp.com/docs/api/resource/field/status)
